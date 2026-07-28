# SQL Injection in COBOL (Embedded SQL / EXEC SQL)

## 1. Background: how COBOL talks to a database

Most COBOL programs don't use string-built SQL like a web app does. They use **embedded SQL**, a precompiler extension supported by Db2, Informix, and Oracle Pro*COBOL. Every SQL statement sits between `EXEC SQL` and `END-EXEC`, and it can reference COBOL variables (called **host variables**, prefixed with `:`) directly:

```cobol
EXEC SQL
    SELECT CUST-NAME, CUST-BALANCE
    INTO :WS-NAME, :WS-BALANCE
    FROM CUSTOMER
    WHERE CUST-ID = :WS-CUST-ID
END-EXEC.
```

This static form, built on host variables, is inherently safe from injection. The precompiler generates a parameterized call to the database driver, the same way a prepared statement works in Java or Python. `WS-CUST-ID` travels as data, never as SQL text, so it cannot change the query's structure.

Problems begin once a program instead builds the SQL statement as a text string at runtime and hands that string to the database using `PREPARE` / `EXECUTE IMMEDIATE`. This is **dynamic SQL**, and it shows up constantly in COBOL systems that need flexible search screens, ad-hoc reporting, or generic batch filters.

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

That looks fine. The problem is that COBOL's `STRING` verb performs no escaping and applies no type checking. It just concatenates bytes. Whatever the user types becomes part of the SQL grammar, not just its data. Db2 has no way to tell the difference between the SQL the developer wrote and the text a user supplied, because by the time `PREPARE` sees it, both are just characters in the same buffer.

## 3. Exploiting it

### 3.1 Authentication / filter bypass

If the terminal operator, or an upstream web front-end feeding this CICS transaction, enters:

```
' OR '1'='1
```

the built statement becomes:

```sql
SELECT ACCT_NO, BALANCE FROM ACCOUNTS WHERE OWNER = '' OR '1'='1'
```

The `WHERE` clause is now always true, so the cursor returns every row in the ACCOUNTS table instead of one customer's record. Every account number and balance in the bank, regardless of who the logged-in operator actually is.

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

Assuming column types and counts line up (attackers usually probe this first with `ORDER BY` or `NULL` padding), the second `SELECT` rides along inside a query the program only intended to use for one purpose, and now returns credential data through a completely unrelated screen.

### 3.3 Data modification / destruction

The same concatenation flaw is often present in dynamically built `UPDATE` and `DELETE` statements too, for example a batch job that builds:

```cobol
STRING 'DELETE FROM AUDIT_LOG WHERE ENTRY_DATE < ' WS-DATE-INPUT
    INTO WS-SQL-STMT
```

Input like:

```
2020-01-01; DELETE FROM AUDIT_LOG WHERE 1=1
```

or a stacked statement, depending on what the driver's `EXECUTE IMMEDIATE` allows, can turn a routine cleanup job into a full table wipe.

### 3.4 Numeric fields, no quotes needed

Not every injectable field is a string. If the field is numeric, developers often assume it's automatically safe because you can't inject SQL syntax into a number. But if it's still built with `STRING` into a text statement, it's just as exposed. There just don't happen to be quotes to break out of:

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

Again returning every row, with no quote characters involved at all. This is a common miss during code review because reviewers pattern-match on `'` characters and skip numeric-looking fields.

### 3.5 ORDER BY and dynamic column injection: why bind markers can't fix everything

Sort screens, or "choose your report layout" screens, often build the column name dynamically. This isn't sloppiness so much as a genuine limitation: a parameter marker can only stand in for a value, never for an identifier such as a table name, column name, or `ORDER BY` target. Db2's own documentation on parameter markers is explicit that they're valid only in specific value positions in a statement, not everywhere text can appear. That's exactly why developers reach for string concatenation when the column name itself needs to vary:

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

or, on databases that support it, a boolean subquery used purely to leak data one bit at a time (see 3.6). Because this class of injection isn't about a mishandled value but about an identifier position that bind variables were never designed to cover, it can't be closed by switching to `?` markers alone. It needs a whitelist, covered in Section 5.

### 3.6 Blind boolean-based injection: no visible output required

Even when the program never displays query results directly, say a batch job that just sets a return-code flag, injection can still leak data by making the program behave differently depending on whether a condition is true, one guess at a time:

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

An attacker who can only see `WS-FOUND-FLAG` (say, a "match found: Y/N" response on a screen or in an API response) can still extract secret data character by character by injecting conditions like:

```
X' UNION SELECT 1 FROM SYSIBM.SYSUSERAUTH WHERE USERID='ADMIN' AND SUBSTR(PASSWORD,1,1)='A
```

and repeating with different guessed characters and positions. It's slow, but fully automatable, and it works even when the program is designed to leak nothing directly. The mere Y/N behavior is enough of a side channel.

### 3.7 Injection via batch input / JCL-supplied parameters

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

can turn a job meant to clear one batch's staging rows into one that wipes the whole table. This matters because batch jobs are often reviewed less carefully than online transactions, on the assumption that the input comes from operations rather than the internet. But JCL and control-card values can originate from upstream automation, scheduling tools, or file transfers that are themselves attacker-reachable.

### 3.8 Second-order injection

The malicious payload doesn't have to be used immediately. It can be stored safely, as a parameterized value, in one step, then unsafely concatenated into a later dynamic statement:

```cobol
      *> Step 1: safely INSERT the raw value using a host variable, no injection here
           EXEC SQL
               INSERT INTO CUSTOMER (CUST_ID, CUST_NAME)
               VALUES (:WS-CUST-ID, :WS-CUST-NAME)
           END-EXEC.

      *> Step 2, run later by a different program: builds a report
      *> by concatenating the stored name back into SQL text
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

If `CUST_NAME` was originally stored as `O'Brien'; DROP TABLE ORDERS; --`, the first `INSERT` is perfectly safe, since host variables don't care about quotes. But the second program, written later by someone who didn't know the name field could contain adversarial content, reintroduces the vulnerability by concatenating that "already in our database, must be safe" value into new SQL text. Parameterization at the point of storage doesn't protect every future consumer of that data, and this handoff between programs is a common blind spot in large mainframe estates where the writer and the reader of a table were never the same team.

## 4. Why this is especially dangerous in COBOL/mainframe environments

### 4.1 No framework safety net

Web frameworks such as Rails, Django, and Spring auto-parameterize queries by default. COBOL precompilers do not. Dynamic SQL is opt-in and entirely the programmer's responsibility, with no default guardrail stopping a `STRING`-built statement from reaching `PREPARE`.

### 4.2 Trust assumptions that no longer hold

Mainframe transactions were historically fed by terminals treated as inherently trusted. As COBOL/CICS/Db2 back ends got wired up behind modern web and mobile front ends, that assumption stopped being true, but a lot of the old validation logic never got added because nobody revisited it when the front door changed.

### 4.3 Privilege amplification through the authorization ID

This is one of the more subtle risks and worth treating on its own. Db2 for z/OS doesn't check "does this end user have permission" the way a web app checks a session. It checks the authorization ID under which the running program executes, which for static SQL is tied to whoever bound the package, and for dynamic SQL can be tied to the plan or package's authorization set, the primary authorization ID, or a role, depending on how the shop has configured `DYNAMICRULES` and related bind options. IBM's package-authorization model means execution rights are checked against the package or plan, not against a specific screen's business logic. If an online CICS transaction's package has been granted read access to a wide set of customer tables so that its normal, intended queries work, a successful injection through that same transaction inherits that same width of access. It doesn't matter that the vulnerable screen was only ever supposed to look up one account. The attacker isn't breaking into Db2; they're borrowing a legitimate credential that was already sitting there with more reach than the screen needed. That's a meaningfully different, and often worse, problem than "unauthorized database access" in the abstract, and it's why RACF-authenticated mainframe environments can still suffer severe SQL injection impact even though nobody's actual RACF ID was ever compromised.

### 4.4 Static SQL and package binding as a structural defense

Static SQL in Db2 for z/OS is compiled and bound into a package ahead of time, during the bind step, and the resulting access paths and authorization checks are fixed at that point. Because the SQL text already exists before the program ever runs, there's no runtime step where attacker-controlled input could reach the parser and change what the statement does; the shape of the query was locked in when the package was bound, not when the transaction executed. That's a stronger argument for static SQL than "it happens to be the safer habit." It's a structural property: injection specifically requires influencing what the database parses as SQL, and static SQL removes runtime parsing of anything user-supplied from the picture entirely.

### 4.5 High-value targets

COBOL still runs core banking, insurance, and government systems. A successful injection can expose or corrupt financial or personal records at scale, and privilege escalation flaws in these systems can let a user gain higher access rights than intended, sometimes because a batch job runs under elevated privileges to begin with.

### 4.6 Weak typing pressure

SQL injection requires an exploitable flaw such as insufficient filtering of input, and COBOL systems often lack strong typing on that input, which is part of why they're particularly exposed. A `PIC X(30)` field will happily hold `' OR '1'='1` with no complaint from the compiler; nothing about the data definition itself signals that the field is about to become part of an executable statement.

### 4.7 Detection gap

Static analysis tooling for COBOL is much less mature than for Java or Python, so these flaws can sit undetected in code that's been running for decades. Failing to validate or sanitize user input before it's embedded in `EXEC SQL` or cursor statements is a recurring root cause, and because dynamic SQL in COBOL lacks the automatic protections found in modern frameworks, the pattern is especially dangerous once it's there.

### 4.8 Modern exposure paths widen the attack surface

Most COBOL programs no longer take input only from 3270 green-screen terminals. Today the same transactions frequently sit behind REST APIs built with z/OS Connect Enterprise Edition, which is designed specifically to expose CICS, IMS, Db2, and MQ-backed programs as callable REST services without rewriting the COBOL underneath; behind CICS web services and URIMAP definitions that let CICS Transaction Server act as its own web application server, parsing JSON directly into COBOL structures; or behind MQ queues and general enterprise service buses that forward messages from other systems entirely. The injection mechanism inside the COBOL program hasn't changed at all. What's changed is that the input reaching `WS-USER-INPUT` might now originate from any client on the internet capable of calling a REST endpoint, several integration hops removed from the mainframe team that wrote the original screen and assumed a trusted terminal operator was on the other end.

## 5. The fix: parameterize, don't concatenate

The correct approach is to keep the SQL text static and pass user data only through host variables or bind markers, even when using dynamic SQL:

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

Here `?` is a bind marker. `WS-USER-INPUT` is sent to the database as a strongly typed parameter value, never as text that gets parsed as part of the SQL grammar, so `' OR '1'='1` is treated as a literal, and unmatched, owner name rather than as SQL syntax.

### 5.1 Why doubling quotes isn't the fix

A surprisingly durable myth in COBOL shops is that doubling embedded single quotes, so `O'Brien` becomes `O''Brien` before it goes into the `STRING`, solves the problem. It narrows one specific attack shape and leaves the rest standing. It does nothing for the numeric-field case in 3.4, nothing for the identifier case in 3.5, and nothing for a database dialect or driver configuration where the escaping rules don't match what the developer assumed. Bind markers and host variables solve the actual problem, which is that user data and SQL grammar are travelling in the same channel. Escaping is a patch on that channel; parameterization removes the channel-sharing entirely.

### 5.2 Stored procedures are not automatically safe

"We're safe because all our SQL lives in stored procedures" is a common line in architecture reviews, and it's only true if those procedures themselves avoid the same mistake. A stored procedure that builds a statement as a string internally and runs it with `EXECUTE IMMEDIATE` has exactly the same exposure as the COBOL program in Section 2; wrapping vulnerable logic in a procedure changes where the code lives, not whether it concatenates untrusted input into SQL text.

### 5.3 Additional hardening layers

- Prefer fully static SQL, meaning host variables with no `PREPARE`, wherever the query shape doesn't need to vary. This removes the risk rather than mitigating it.
- Where dynamic SQL genuinely is needed, for instance variable `WHERE` clause construction, only concatenate column names, table names, or operators from a fixed, whitelisted set, never raw end-user text, and pass all values through bind variables.
- Validate and type-check input at the copybook or screen level (length, character set, numeric ranges) before it ever reaches a `STRING` statement.
- Apply least-privilege database IDs to each transaction's bound package, so that even a successful injection is limited in the tables and rows it can reach; this is the direct countermeasure to the privilege-amplification problem in 4.3.
- Where the environment supports it, use `DYNAMICRULES` bind options to control which authorization ID dynamic SQL runs under, rather than defaulting to the widest available scope.

## 6. Finding it: what to look for in code review

Grepping a codebase for `PREPARE` finds only the last link in the chain. The more useful search starts one step earlier: every `STRING`, `UNSTRING`, `INSPECT`, or `MOVE` operation that writes into a variable that is later referenced by a `PREPARE` or `EXECUTE IMMEDIATE` statement anywhere else in the program. Tracing that data flow matters because the SQL text is frequently assembled across several paragraphs, sometimes across a `CALL`ed subprogram, before it's ever handed to the database, so a reviewer scanning only for `PREPARE` can miss the actual construction site entirely. A few checks that catch the patterns in this document specifically:

- Any `WORKING-STORAGE` field that both receives external input (a CICS map, an `ACCEPT`, a parameter passed from a caller) and later appears inside a `STRING ... INTO` statement whose target feeds a `PREPARE`.
- Numeric-looking host variables defined as `PIC X` rather than a numeric picture clause, since these are the fields reviewers most often wave through (Section 3.4).
- Any place a "sort column" or "report layout" parameter is concatenated directly rather than mapped through a fixed set of allowed values (Section 3.5).
- Batch programs reading `PARM=` or `SYSIN` control cards that feed into dynamic SQL, since these get less scrutiny than online transactions (Section 3.7).
- Tables populated through one program and later read back into a `STRING`-built statement by a different program, which is the second-order pattern in 3.8 and rarely shows up in a single-program review.

## 7. Summary

| | Vulnerable pattern | Safe pattern |
|---|---|---|
| SQL construction | Concatenates raw input into a string, then `PREPARE`s it | Static SQL text with `?` bind markers or host variables |
| Input handling | Treated as SQL text | Treated as typed data |
| Result of `' OR '1'='1` | Query logic changes, returns or affects unintended rows | Treated as a literal string; no match, no effect on query logic |
| Privilege exposure | Injection inherits the full access granted to the transaction's bound package | Bind markers can't widen a query's reach beyond what it was written to do |

The underlying cause is the same as SQL injection in any language: letting user-controlled data influence the structure of a query, not just its values. COBOL is exposed to it not because the language is special, but because embedded-SQL precompilers offer a static, host-variable form that developers sometimes bypass in favor of string-built dynamic SQL for flexibility, reintroducing the same web-app SQLi mistake into a mainframe context that now, more often than not, sits one REST call away from the open internet.

---
*This document is for defensive and educational purposes. Understanding this pattern is what lets you find and fix it in legacy COBOL/Db2 codebases through code review or static analysis.*
