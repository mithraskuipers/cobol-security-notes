# SQL Injection in COBOL (Embedded SQL / EXEC SQL)

## 1. Background: how COBOL talks to a database

Most COBOL programs don't use string-built SQL like a web app does — they use **embedded SQL**, a precompiler extension supported by DB2, Informix, Oracle Pro*COBOL, etc. Every SQL statement is wrapped between `EXEC SQL` and `END-EXEC`, and it can reference COBOL variables (called **host variables**, prefixed with `:`) directly:

```cobol
EXEC SQL
    SELECT CUST-NAME, CUST-BALANCE
    INTO :WS-NAME, :WS-BALANCE
    FROM CUSTOMER
    WHERE CUST-ID = :WS-CUST-ID
END-EXEC.
```

This static form, using host variables, is **inherently safe** from injection — the precompiler generates a parameterized call to the database driver, the same way a prepared statement works in Java or Python. The value of `WS-CUST-ID` is passed as data, never as part of the SQL text, so it can't change the query's structure.

The vulnerability appears when a program instead builds the SQL statement **as a text string at runtime** and hands that string to the database using `PREPARE` / `EXECUTE IMMEDIATE`. This is called **dynamic SQL**, and it's common in COBOL systems that need flexible search screens, ad-hoc reporting, or generic batch filters.

## 2. The vulnerable pattern

```cobol
       WORKING-STORAGE SECTION.
       01  WS-SQL-STMT        PIC X(200).
       01  WS-USER-INPUT      PIC X(30).   *> comes from a screen/CICS map

       PROCEDURE DIVISION.
           MOVE SPACES TO WS-SQL-STMT

      *    Build the query by concatenating raw user input
           STRING
               'SELECT ACCT_NO, BALANCE FROM ACCOUNTS WHERE OWNER = '''
               DELIMITED BY SIZE
               WS-USER-INPUT
               DELIMITED BY SIZE
               ''''
               DELIMITED BY SIZE
               INTO WS-SQL-STMT
           END-STRING

           EXEC SQL
               PREPARE STMT1 FROM :WS-SQL-STMT
           END-EXEC

           EXEC SQL
               DECLARE CUR1 CURSOR FOR STMT1
           END-EXEC

           EXEC SQL
               OPEN CUR1
           END-EXEC.
```

If `WS-USER-INPUT` is `"SMITH"`, the generated statement is:

```sql
SELECT ACCT_NO, BALANCE FROM ACCOUNTS WHERE OWNER = 'SMITH'
```

That looks fine. The problem is that COBOL's `STRING` verb performs no escaping and applies no type checking — it just concatenates bytes. Whatever the user types becomes part of the SQL grammar, not just its data.

## 3. Exploiting it

### 3.1 Authentication / filter bypass

If the terminal operator (or an upstream web front-end feeding this CICS transaction) enters:

```
' OR '1'='1
```

the built statement becomes:

```sql
SELECT ACCT_NO, BALANCE FROM ACCOUNTS WHERE OWNER = '' OR '1'='1'
```

The `WHERE` clause is now always true, so the cursor returns **every row in the ACCOUNTS table** instead of one customer's record — every account number and balance in the bank, regardless of who the logged-in operator actually is.

### 3.2 Data exfiltration via UNION

If the input field is echoed into a report or the calling program displays whatever the query returns, an attacker can widen the attack with a `UNION`:

```
X' UNION SELECT USERID, PASSWORD FROM SYSIBM.SYSUSERAUTH --
```

Result:

```sql
SELECT ACCT_NO, BALANCE FROM ACCOUNTS WHERE OWNER = 'X'
UNION SELECT USERID, PASSWORD FROM SYSIBM.SYSUSERAUTH --'
```

Assuming column types/counts line up (attackers usually probe this first with `ORDER BY` or `NULL` padding), the second `SELECT` rides along inside a query the program only intended to use for one purpose, and now returns credential data through a completely unrelated screen.

### 3.3 Data modification / destruction

The same concatenation flaw is often present in dynamically built `UPDATE`/`DELETE` statements too, e.g. a batch job that builds:

```cobol
STRING 'DELETE FROM AUDIT_LOG WHERE ENTRY_DATE < ' WS-DATE-INPUT
    INTO WS-SQL-STMT
```

Input like:

```
2020-01-01; DELETE FROM AUDIT_LOG WHERE 1=1
```

(or a stacked statement, depending on what the DB driver's `EXECUTE IMMEDIATE` allows) can turn a routine cleanup job into a full table wipe.

## 3.4 Numeric fields — no quotes needed

Not every injectable field is a string. If the field is numeric, developers often assume it's automatically safe because "you can't inject SQL syntax into a number." But if it's still built with `STRING` into a text statement, it's just as exposed — there just don't happen to be quotes to break out of:

```cobol
       01  WS-ACCT-ID         PIC X(10).   *> raw text from a web front-end,
                                            *> not yet validated as numeric

       STRING
           'SELECT BALANCE FROM ACCOUNTS WHERE ACCT_ID = '
           DELIMITED BY SIZE
           WS-ACCT-ID
           DELIMITED BY SIZE
           INTO WS-SQL-STMT
       END-STRING.
```

Normal input `1001` produces:

```sql
SELECT BALANCE FROM ACCOUNTS WHERE ACCT_ID = 1001
```

Malicious input `1001 OR 1=1` produces:

```sql
SELECT BALANCE FROM ACCOUNTS WHERE ACCT_ID = 1001 OR 1=1
```

— again returning every row, with no quote characters involved at all. This is a common miss during code review because reviewers pattern-match on `'` characters and skip numeric-looking fields.

## 3.5 `ORDER BY` / dynamic column injection

Sort or "choose your report layout" screens often build the column name dynamically, since a bind variable can't be used for identifiers like column or table names — only for values:

```cobol
       STRING
           'SELECT NAME, DEPT, SALARY FROM EMPLOYEE ORDER BY '
           DELIMITED BY SIZE
           WS-SORT-COLUMN
           DELIMITED BY SIZE
           INTO WS-SQL-STMT
       END-STRING.
```

If `WS-SORT-COLUMN` is expected to be `NAME`, `DEPT`, or `SALARY`, an attacker can instead supply:

```
SALARY) ; SELECT PASSWORD FROM SYSIBM.SYSUSERAUTH --
```

or, on databases that support it, a boolean subquery used purely to leak data one bit at a time (see 3.6). Because bind variables can't parameterize identifiers, this class of injection can't be fixed with `?` alone — it needs a whitelist (see Section 5).

## 3.6 Blind boolean-based injection (no visible output needed)

Even when the program never displays query results directly — say, a batch job that just sets a return-code flag — injection can still leak data by making the program behave differently depending on whether a condition is true, one guess at a time:

```cobol
       STRING
           'SELECT 1 FROM DUAL WHERE EXISTS (SELECT 1 FROM ACCOUNTS '
           'WHERE OWNER = '''
           DELIMITED BY SIZE
           WS-USER-INPUT
           DELIMITED BY SIZE
           ''')'
           DELIMITED BY SIZE
           INTO WS-SQL-STMT
       END-STRING.

       EXEC SQL
           PREPARE STMT1 FROM :WS-SQL-STMT
       END-EXEC
       EXEC SQL
           EXECUTE STMT1
       END-EXEC.

       IF SQLCODE = 0
           MOVE 'Y' TO WS-FOUND-FLAG
       ELSE
           MOVE 'N' TO WS-FOUND-FLAG
       END-IF.
```

An attacker who can only see `WS-FOUND-FLAG` (e.g. a "match found: Y/N" response on a screen or in an API response) can still extract secret data character-by-character by injecting conditions like:

```
X' UNION SELECT 1 FROM SYSIBM.SYSUSERAUTH WHERE USERID='ADMIN' AND SUBSTR(PASSWORD,1,1)='A
```

and repeating with different guessed characters/positions. It's slow, but fully automatable, and it works even when the program is designed to leak nothing directly — the mere Y/N behavior is enough of a side channel.

## 3.7 Injection via batch input / JCL-supplied parameters

Not all COBOL input comes from an online screen. Many programs read filter values from a batch input file, a `PARM=` string on the `EXEC` card in JCL, or a control card read via `ACCEPT`:

```cobol
       PROCEDURE DIVISION.
           ACCEPT WS-FILTER-VALUE FROM SYSIN.

           STRING
               'DELETE FROM STAGING_TABLE WHERE BATCH_ID = '''
               DELIMITED BY SIZE
               WS-FILTER-VALUE
               DELIMITED BY SIZE
               ''''
               DELIMITED BY SIZE
               INTO WS-SQL-STMT
           END-STRING.
```

A control card of:

```
B100'; DELETE FROM STAGING_TABLE WHERE '1'='1
```

can turn a job meant to clear one batch's staging rows into one that wipes the whole table. This matters because batch jobs are often reviewed less carefully than online transactions — the input "comes from operations, not the internet" — but JCL/control-card values can originate from upstream automation, scheduling tools, or file transfers that are themselves attacker-reachable.

## 3.8 Second-order injection

The malicious payload doesn't have to be used immediately — it can be stored safely (as a parameterized value) in one step, then unsafely concatenated into a *later* dynamic statement:

```cobol
      *> Step 1: safely INSERT the raw value using a host variable — no injection here
           EXEC SQL
               INSERT INTO CUSTOMER (CUST_ID, CUST_NAME)
               VALUES (:WS-CUST-ID, :WS-CUST-NAME)
           END-EXEC.

      *> Step 2, run later by a different program: builds a report
      *> by concatenating the *stored* name back into SQL text
           EXEC SQL
               SELECT CUST_NAME INTO :WS-NAME
               FROM CUSTOMER WHERE CUST_ID = :WS-CUST-ID
           END-EXEC.

           STRING
               'SELECT * FROM ORDERS WHERE CUST_NAME = '''
               DELIMITED BY SIZE
               WS-NAME
               DELIMITED BY SIZE
               ''''
               DELIMITED BY SIZE
               INTO WS-SQL-STMT
           END-STRING.
```

If `CUST_NAME` was originally stored as `O'Brien'; DROP TABLE ORDERS; --`, the first `INSERT` is perfectly safe (host variables don't care about quotes). But the *second* program, written later by someone who didn't know the name field could contain adversarial content, reintroduces the vulnerability by concatenating that "already in our database, must be safe" value into new SQL text. This is a common blind spot: parameterization at the point of storage doesn't protect every future consumer of that data.

## 4. Why this is especially dangerous in COBOL/mainframe environments

- **No framework safety net.** Web frameworks (Rails, Django, Spring) auto-parameterize queries by default; COBOL precompilers do not — dynamic SQL is opt-in and 100% the programmer's responsibility.
- **Trust assumptions.** Mainframe transactions were historically fed by "trusted" internal terminals. As COBOL/CICS/DB2 back-ends got wired up behind modern web and mobile front-ends, that trust assumption stopped being true, but a lot of the old validation logic never got added.
- **High-value targets.** COBOL still runs core banking, insurance, and government systems, so a successful injection can expose or corrupt financial or personal records at scale — <cite index="4-1">privilege escalation flaws in these systems can let a user gain higher access rights than intended, sometimes because a batch job runs under elevated privileges</cite>.
- **Weak typing pressure.** <cite index="1-1">SQL injection requires an exploitable flaw such as insufficient filtering of input, and COBOL systems often lack strong typing on that input, which is part of why they're particularly exposed.</cite>
- **Detection gap.** Static analysis tooling for COBOL is much less mature than for Java/Python, so these flaws can sit undetected in code that's been running for decades. <cite index="2-1">Failing to validate or sanitize user input before it's embedded in EXEC SQL or cursor statements is a recurring root cause, and because dynamic SQL in COBOL lacks the automatic protections found in modern frameworks, the pattern is especially dangerous.</cite>

## 5. The fix: parameterize, don't concatenate

The correct approach is to keep the SQL text **static** and pass user data only through host variables — even when using dynamic SQL, you can (and should) use placeholders:

```cobol
       WORKING-STORAGE SECTION.
       01  WS-SQL-STMT        PIC X(200)
           VALUE 'SELECT ACCT_NO, BALANCE FROM ACCOUNTS WHERE OWNER = ?'.
       01  WS-USER-INPUT      PIC X(30).

       PROCEDURE DIVISION.
           EXEC SQL
               PREPARE STMT1 FROM :WS-SQL-STMT
           END-EXEC

           EXEC SQL
               DECLARE CUR1 CURSOR FOR STMT1
           END-EXEC

           EXEC SQL
               OPEN CUR1 USING :WS-USER-INPUT
           END-EXEC.
```

Here `?` is a bind marker. `WS-USER-INPUT` is sent to the database as a strongly-typed parameter value, never as text that gets parsed as part of the SQL grammar — so `' OR '1'='1` is treated as a literal (and unmatched) owner name, not as SQL syntax.

Additional hardening layers commonly recommended for COBOL/DB2 shops:

- Prefer fully **static SQL** (host variables, no `PREPARE`) wherever the query shape doesn't need to vary — this removes the risk entirely rather than mitigating it.
- Where dynamic SQL genuinely is needed (e.g., variable `WHERE` clause construction), only concatenate **column/table names or operators from a fixed, whitelisted set** — never raw end-user text — and pass all *values* through bind variables.
- Validate and type-check input at the copybook/screen level (length, character set, numeric ranges) before it ever reaches a `STRING` statement.
- Run static analysis tools against COBOL sources specifically looking for `STRING`/`INSPECT`-built SQL text feeding `EXEC SQL PREPARE`/`EXECUTE IMMEDIATE`.
- Apply least-privilege database IDs to each transaction so that even a successful injection is limited in the tables/rows it can reach.

## 6. Summary

| | Vulnerable pattern | Safe pattern |
|---|---|---|
| SQL construction | Concatenates raw input into a string, then `PREPARE`s it | Static SQL text with `?` bind markers or host variables |
| Input handling | Treated as SQL text | Treated as typed data |
| Result of `' OR '1'='1` | Query logic changes, returns/affects unintended rows | Treated as a literal string; no match, no effect on query logic |

The underlying cause is identical to SQL injection in any language: **letting user-controlled data influence the structure of a query, not just its values.** COBOL is exposed to it not because the language is special, but because embedded-SQL precompilers offer a static, host-variable form that developers sometimes bypass in favor of string-built dynamic SQL for flexibility — reintroducing the exact web-app SQLi mistake into a mainframe context.

---
*This document is for defensive/educational purposes — understanding this pattern is what lets you find and fix it in legacy COBOL/DB2 codebases via code review or static analysis.*
