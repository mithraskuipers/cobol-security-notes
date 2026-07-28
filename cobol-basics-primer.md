# COBOL Basics: A Primer for Total Beginners

This is the "how does this language actually work" companion to the other two files (`safe-cobol-programming.md` and `sql-injection-in-cobol.md`). It covers program structure, declaring/initializing variables, writing "functions," importing shared code, running SQL, and how you actually compile and run a COBOL program.

## 1. The four divisions — every COBOL program has this shape

A COBOL source file is split into up to four **divisions**, always in this order. Think of them as: *who am I* / *what's my environment* / *what data do I use* / *what do I actually do*.

```cobol
       IDENTIFICATION DIVISION.
       PROGRAM-ID. HELLO-WORLD.

       ENVIRONMENT DIVISION.
       INPUT-OUTPUT SECTION.
       FILE-CONTROL.
           *> file assignments go here (see Section 8)

       DATA DIVISION.
       WORKING-STORAGE SECTION.
           *> variable declarations go here

       PROCEDURE DIVISION.
           *> your actual logic (statements) go here
           DISPLAY "Hello, world!".
           STOP RUN.
```

- **IDENTIFICATION DIVISION** — just names the program (`PROGRAM-ID`). Minimal, mandatory.
- **ENVIRONMENT DIVISION** — describes the outside world: which files are attached to which physical names, what hardware/OS quirks apply. Optional if the program doesn't touch files.
- **DATA DIVISION** — every variable the program will use is declared here (mainly in `WORKING-STORAGE SECTION`), before any logic runs. Unlike C/Python, you can't declare a variable inline in the middle of your code — all data is declared up front.
- **PROCEDURE DIVISION** — the actual executable statements, similar to the body of `main()` in C. `STOP RUN` ends the program, like `return` from `main`.

**Column rules (older/fixed format):** classic COBOL cares about column position — code typically starts at column 8+ (Area A for divisions/paragraph names, Area B for statements), and columns 1–6 are reserved for line numbers, column 7 for a comment marker (`*`). Modern compilers (GnuCOBOL, IBM Enterprise COBOL with `FREE` option) support free-format source that ignores this, but you'll see the column-aligned style constantly in real-world/legacy code, which is why the examples here follow it.

## 2. Declaring variables

Variables live in `WORKING-STORAGE SECTION`, each with a **level number**, a **name**, and a `PIC` (picture) clause describing its shape:

```cobol
       DATA DIVISION.
       WORKING-STORAGE SECTION.
       01  WS-CUSTOMER-NAME      PIC X(30).      *> 30-char text field
       01  WS-AGE                PIC 9(3).       *> 3-digit unsigned number
       01  WS-BALANCE            PIC S9(7)V99.   *> signed, 7 digits, 2 decimals
       01  WS-ACTIVE-FLAG        PIC X VALUE "Y". *> single character, defaulted
```

- `01` is a top-level item; you can nest fields under a group using higher numbers (`05`, `10`, etc. — see the group example below). Level numbers just express nesting, similar to a struct in C.
- `PIC X(n)` = alphanumeric (text) field, `n` characters long.
- `PIC 9(n)` = unsigned numeric with `n` digits. `PIC S9(n)` = signed numeric.
- `V` marks an implied decimal point — it doesn't take up a storage byte, it just tells the compiler where the decimal point *would* go for arithmetic (so `S9(7)V99` holds values like `1234567.89` but stores it as a 9-digit run of bytes plus a sign).
- Grouping fields into a record (like a C `struct`):

```cobol
       01  WS-CUSTOMER-RECORD.
           05  WS-CUST-ID        PIC 9(6).
           05  WS-CUST-NAME      PIC X(30).
           05  WS-CUST-BALANCE   PIC S9(7)V99.
```

You can refer to the whole group (`WS-CUSTOMER-RECORD`) or any individual field (`WS-CUST-NAME`) by name.

## 3. Initializing variables

As covered in `safe-cobol-programming.md`, COBOL does **not** guarantee zero/blank content unless you say so. Two ways to initialize:

```cobol
       01  WS-COUNT       PIC 9(4) VALUE ZERO.     *> set at compile time, once
       01  WS-STATUS      PIC X    VALUE SPACE.
       01  WS-TOTAL       PIC 9(9)V99 VALUE ZEROS.
```

`VALUE` sets the field's starting content whenever the program's storage is (re)initialized. For resetting an entire group record at runtime (e.g., inside a loop, between records), use `INITIALIZE` instead of listing every field by hand:

```cobol
       PROCEDURE DIVISION.
           INITIALIZE WS-CUSTOMER-RECORD.
```

## 4. Basic statements: assigning, displaying, doing arithmetic

```cobol
       PROCEDURE DIVISION.
           MOVE "SMITH" TO WS-CUST-NAME.       *> assignment (see truncation warning below)
           MOVE 42 TO WS-AGE.

           DISPLAY "Customer name: " WS-CUST-NAME.  *> print to console/log
           ACCEPT WS-AGE FROM SYSIN.                *> read a value in (from input stream)

           ADD 1 TO WS-COUNT.
           SUBTRACT 1 FROM WS-COUNT.
           COMPUTE WS-TOTAL = WS-BALANCE * 1.05.     *> COMPUTE = general arithmetic expr.
```

`MOVE` is the everyday assignment statement, `DISPLAY` is your `printf`/`console.log`, `ACCEPT` reads input. `COMPUTE` lets you write a normal-looking arithmetic expression instead of chaining `ADD`/`SUBTRACT`/`MULTIPLY`/`DIVIDE` verbs one at a time.

### Conditionals

```cobol
       PROCEDURE DIVISION.
           IF WS-AGE >= 18
               DISPLAY "Adult"
           ELSE
               DISPLAY "Minor"
           END-IF.

           EVALUATE WS-STATUS
               WHEN "A"
                   DISPLAY "Active"
               WHEN "I"
                   DISPLAY "Inactive"
               WHEN OTHER
                   DISPLAY "Unknown status"
           END-EVALUATE.
```

`EVALUATE` is COBOL's `switch`/`match` statement.

### Loops

COBOL doesn't have a `for`/`while` keyword — looping is done with `PERFORM`:

```cobol
       PROCEDURE DIVISION.
           PERFORM VARYING WS-IDX FROM 1 BY 1 UNTIL WS-IDX > 10
               DISPLAY "Iteration: " WS-IDX
           END-PERFORM.

           PERFORM UNTIL WS-EOF-FLAG = "Y"
               *> read next record, set WS-EOF-FLAG when done
               PERFORM READ-NEXT-RECORD
           END-PERFORM.
```

`PERFORM VARYING` is a counted loop (like a `for`), `PERFORM UNTIL` is a condition-checked loop (like a `while`).

## 5. "Functions" — paragraphs, sections, and real subprograms

COBOL has two different things that map onto "function," and it's worth knowing both:

### 5.1 Paragraphs — named blocks you jump to with `PERFORM` (same program, same memory)

This is the everyday equivalent of breaking code into local functions, but it's really more like a named label you can jump to — paragraphs don't take parameters or return values, they just share whatever variables are declared in `WORKING-STORAGE`:

```cobol
       PROCEDURE DIVISION.
           PERFORM INITIALIZE-TOTALS.
           PERFORM PROCESS-ALL-RECORDS.
           PERFORM PRINT-REPORT.
           STOP RUN.

       INITIALIZE-TOTALS.
           MOVE ZERO TO WS-TOTAL.

       PROCESS-ALL-RECORDS.
           PERFORM UNTIL WS-EOF-FLAG = "Y"
               PERFORM READ-NEXT-RECORD
           END-PERFORM.

       READ-NEXT-RECORD.
           READ CUSTOMER-FILE
               AT END MOVE "Y" TO WS-EOF-FLAG
               NOT AT END ADD 1 TO WS-COUNT
           END-READ.

       PRINT-REPORT.
           DISPLAY "Total records: " WS-COUNT.
```

Because everything's shared `WORKING-STORAGE`, there's no "passing arguments" — every paragraph can see and modify every variable, which is powerful but also why uncontrolled global-style state is a common source of COBOL bugs (a paragraph deep in the program accidentally clobbers a variable another part of the program still needed).

### 5.2 Subprograms — separate compiled units, called with `CALL`, with real parameters (this is closer to an actual "function")

A subprogram is its own compiled COBOL program with its own `PROCEDURE DIVISION`, but it declares a `LINKAGE SECTION` for the parameters it receives — this is the real parameter-passing mechanism:

```cobol
      *> ---- CALLING PROGRAM ----
       PROCEDURE DIVISION.
           MOVE 100 TO WS-INPUT-VALUE.
           CALL "CALCULATE-TAX" USING WS-INPUT-VALUE WS-RESULT.
           DISPLAY "Tax: " WS-RESULT.

      *> ---- SUBPROGRAM: CALCULATE-TAX.CBL ----
       IDENTIFICATION DIVISION.
       PROGRAM-ID. CALCULATE-TAX.

       DATA DIVISION.
       LINKAGE SECTION.
       01  LS-INPUT-VALUE     PIC 9(7)V99.
       01  LS-RESULT          PIC 9(7)V99.

       PROCEDURE DIVISION USING LS-INPUT-VALUE LS-RESULT.
           COMPUTE LS-RESULT = LS-INPUT-VALUE * 0.08.
           GOBACK.
```

- `LINKAGE SECTION` fields don't own their own storage — they're aliases pointing at whatever the caller passed in, similar to pass-by-reference parameters.
- `PROCEDURE DIVISION USING ...` lists the parameters, in the same order the caller's `CALL ... USING` lists them.
- `GOBACK` (or `EXIT PROGRAM`) returns control to the caller, roughly like `return`.

This is the closer analogue to what you'd call a "function" in C — separately compiled, with real (if position-based, not named) parameters.

## 6. Importing shared code — the `COPY` statement

COBOL's version of `#include`/`import` is `COPY`, and it's almost always used for shared data structure definitions (called **copybooks**) rather than logic:

```cobol
       DATA DIVISION.
       WORKING-STORAGE SECTION.
           COPY CUSTREC.
```

If `CUSTREC` (a separate copybook file/member, typically named `CUSTREC.CPY` or a PDS member called `CUSTREC`) contains:

```cobol
       01  CUST-RECORD.
           05  CUST-ID         PIC 9(6).
           05  CUST-NAME       PIC X(30).
           05  CUST-BALANCE    PIC S9(7)V99.
```

then at compile time, the compiler literally pastes that text in-place — it's a textual copy/paste, not a module system with its own namespace like Python's `import`. This matters practically: if two copybooks declare a field with the same name, you'll get a conflict, and copybook changes require every program that copies it to be **recompiled**, not just relinked.

`COPY` is also used for shared SQL table definitions (a copybook containing the host-variable layout that matches a table), and for standard record layouts shared across many programs in the same shop — this is how large COBOL codebases avoid re-typing the same record structure in fifty different programs.

## 7. Using SQL from COBOL

As covered in more depth in `sql-injection-in-cobol.md`, SQL is embedded directly in the source between `EXEC SQL` and `END-EXEC`, and a **precompiler** (part of the DB2/Informix/Oracle toolchain) processes those blocks before the regular COBOL compiler ever sees the file.

```cobol
       DATA DIVISION.
       WORKING-STORAGE SECTION.
           EXEC SQL INCLUDE SQLCA END-EXEC.   *> standard status-communication area

       01  WS-CUST-ID       PIC 9(6).
       01  WS-CUST-NAME     PIC X(30).
       01  WS-CUST-BALANCE  PIC S9(7)V99.

       PROCEDURE DIVISION.
           MOVE 100234 TO WS-CUST-ID.

           EXEC SQL
               SELECT CUST_NAME, CUST_BALANCE
               INTO :WS-CUST-NAME, :WS-CUST-BALANCE
               FROM CUSTOMER
               WHERE CUST_ID = :WS-CUST-ID
           END-EXEC.

           EVALUATE SQLCODE
               WHEN 0
                   DISPLAY "Balance: " WS-CUST-BALANCE
               WHEN 100
                   DISPLAY "No matching customer"
               WHEN OTHER
                   DISPLAY "SQL error: " SQLCODE
           END-EVALUATE.
```

- `EXEC SQL INCLUDE SQLCA END-EXEC` pulls in the standard **SQL Communication Area**, whose `SQLCODE` field tells you whether the last SQL statement succeeded (`0`), found nothing (`100`), or failed (negative codes, each meaning something specific to the database).
- A `:` prefix on a COBOL variable inside `EXEC SQL` (`:WS-CUST-ID`) marks it as a **host variable** — a bridge between COBOL storage and the SQL statement. This is the safe, parameterized form (see the SQL injection doc for what happens when programs instead build SQL as a raw string).
- For statements returning multiple rows, you declare and step through a **cursor**:

```cobol
           EXEC SQL
               DECLARE CUST-CURSOR CURSOR FOR
               SELECT CUST_ID, CUST_NAME FROM CUSTOMER
               WHERE CUST_BALANCE > 1000
           END-EXEC.

           EXEC SQL OPEN CUST-CURSOR END-EXEC.

           PERFORM UNTIL SQLCODE NOT = 0
               EXEC SQL
                   FETCH CUST-CURSOR INTO :WS-CUST-ID, :WS-CUST-NAME
               END-EXEC
               IF SQLCODE = 0
                   DISPLAY WS-CUST-ID " " WS-CUST-NAME
               END-IF
           END-PERFORM.

           EXEC SQL CLOSE CUST-CURSOR END-EXEC.
```

`OPEN` starts the query, `FETCH` pulls one row at a time into host variables, `CLOSE` releases it — conceptually the same shape as iterating a database cursor/result set in any other language.

## 8. Reading and writing files (the non-SQL data access path)

Plenty of COBOL still reads flat files instead of (or alongside) a database. You declare the file in `ENVIRONMENT DIVISION`/`FILE-CONTROL`, describe its record layout in `FILE SECTION`, then `OPEN`/`READ`/`WRITE`/`CLOSE` it:

```cobol
       ENVIRONMENT DIVISION.
       INPUT-OUTPUT SECTION.
       FILE-CONTROL.
           SELECT CUSTOMER-FILE ASSIGN TO "CUSTOMER.DAT"
               ORGANIZATION IS SEQUENTIAL
               FILE STATUS IS WS-FILE-STATUS.

       DATA DIVISION.
       FILE SECTION.
       FD  CUSTOMER-FILE.
       01  CUSTOMER-RECORD.
           05  CUST-ID         PIC 9(6).
           05  CUST-NAME       PIC X(30).

       WORKING-STORAGE SECTION.
       01  WS-FILE-STATUS      PIC X(2).

       PROCEDURE DIVISION.
           OPEN INPUT CUSTOMER-FILE.
           IF WS-FILE-STATUS NOT = "00"
               DISPLAY "Open failed: " WS-FILE-STATUS
               STOP RUN
           END-IF.

           READ CUSTOMER-FILE
               AT END DISPLAY "No records"
               NOT AT END DISPLAY CUST-NAME
           END-READ.

           CLOSE CUSTOMER-FILE.
```

(Full defensive handling of `FILE STATUS` is covered in `safe-cobol-programming.md`, Section 4.)

## 9. Compiling and running a COBOL program

This differs a lot depending on environment. Two common cases:

### 9.1 On a modern machine (GnuCOBOL, free/open-source)

```bash
# compile a standalone executable
cobc -x -o hello hello.cbl

# run it
./hello
```

`-x` tells GnuCOBOL to produce an executable (rather than a module/library), `-o` names the output file. This is the easiest way to try COBOL locally without a mainframe.

### 9.2 On an IBM mainframe (z/OS, the classic environment)

There's no single "compile and run" command — instead you submit a **JCL job** that chains together separate steps: compile, link-edit (link the compiled object into an executable load module), then run:

```jcl
//COMPRUN  JOB (ACCT),'COMPILE AND RUN',CLASS=A,MSGCLASS=X
//STEP1    EXEC PGM=IGYCRCTL           * the COBOL compiler
//SYSIN    DD DSN=MY.SOURCE(HELLO),DISP=SHR
//SYSLIN   DD DSN=&&OBJSET,DISP=(MOD,PASS),UNIT=SYSDA
//STEP2    EXEC PGM=IEWL,COND=(5,LT,STEP1)   * link-editor
//SYSLIN   DD DSN=&&OBJSET,DISP=(OLD,DELETE)
//SYSLMOD  DD DSN=MY.LOADLIB(HELLO),DISP=SHR
//STEP3    EXEC PGM=HELLO,COND=(5,LT,STEP2)  * run the program
```

If SQL (`EXEC SQL`) is embedded, there's an extra step before compilation: the **DB2 precompiler** strips out the `EXEC SQL` blocks, replaces them with generated `CALL` statements to the database runtime, and produces a "DBRM" (database request module) that gets bound to the database separately from the compile/link steps above.

If this is running under **CICS** (the transaction-processing middleware used for online/interactive mainframe programs, as opposed to batch), there's a similar extra precompile step for `EXEC CICS` commands, and the program is invoked by typing its transaction ID at a terminal rather than being run directly.

## 10. Putting it together — a small complete example

```cobol
       IDENTIFICATION DIVISION.
       PROGRAM-ID. GREET-CUSTOMER.

       DATA DIVISION.
       WORKING-STORAGE SECTION.
       01  WS-CUST-NAME       PIC X(30) VALUE SPACES.
       01  WS-CUST-AGE        PIC 9(3)  VALUE ZERO.

       PROCEDURE DIVISION.
       MAIN-LOGIC.
           DISPLAY "Enter customer name: ".
           ACCEPT WS-CUST-NAME.

           DISPLAY "Enter customer age: ".
           ACCEPT WS-CUST-AGE.

           PERFORM VALIDATE-AGE.
           PERFORM GREET.

           STOP RUN.

       VALIDATE-AGE.
           IF WS-CUST-AGE IS NOT NUMERIC OR WS-CUST-AGE > 150
               DISPLAY "Invalid age, defaulting to 0"
               MOVE ZERO TO WS-CUST-AGE
           END-IF.

       GREET.
           IF WS-CUST-AGE >= 18
               DISPLAY "Hello, " WS-CUST-NAME ". Welcome!"
           ELSE
               DISPLAY "Hello, " WS-CUST-NAME ". Please provide guardian consent."
           END-IF.
```

This ties together: divisions, `WORKING-STORAGE` declarations with `VALUE` defaults, `ACCEPT`/`DISPLAY`, a validation paragraph (echoing the defensive habits from `safe-cobol-programming.md`), a conditional, and paragraph-based "functions" called with `PERFORM`.

## Quick terminology cheat-sheet

| Term | Rough equivalent |
|---|---|
| Division | Major section of the whole file (identification / environment / data / procedure) |
| `WORKING-STORAGE SECTION` | Where all variables are declared |
| `PIC` clause | Type declaration (`X` = text, `9` = number) |
| `VALUE` clause | Initializer, like `= 0` at declaration |
| Paragraph | Named block of statements, invoked with `PERFORM` — shares all program variables (no parameters) |
| Subprogram + `CALL` | Separately compiled unit with real parameters via `LINKAGE SECTION` — closest thing to a "function" |
| `COPY` | `#include`/`import` — textual copybook inclusion at compile time |
| `EXEC SQL` / `END-EXEC` | Embedded SQL block, processed by a precompiler before the COBOL compiler |
| Host variable (`:name`) | A COBOL variable referenced inside SQL — the safe, parameterized bridge to the database |
| `SQLCODE` | Return/status code after any SQL statement — always check it |
| `FILE STATUS` | Return/status code after any file operation — always check it |
| JCL | Job Control Language — mainframe batch scripting, roughly like a shell script that chains compile/link/run steps |
