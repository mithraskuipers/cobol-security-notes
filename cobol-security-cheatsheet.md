# COBOL Cheatsheet (for C/Python devs doing security review)

COBOL translated into concepts you already know. No fluff.

---

## 1. Program structure

Every COBOL file is split into 4 sections, always in this exact order. Think of it as one file that is forced to separate "name of program", "external stuff it touches", "variable declarations", and "actual code" into four labeled zones instead of letting you mix them freely.

```cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. MYPROG.

ENVIRONMENT DIVISION.

DATA DIVISION.
WORKING-STORAGE SECTION.
01 WS-COUNTER PIC 9(4) VALUE 0.

PROCEDURE DIVISION.
DISPLAY WS-COUNTER.
STOP RUN.
```

Line by line, what this means:

- `IDENTIFICATION DIVISION.` and `PROGRAM-ID. MYPROG.` just name the program. Comparable to a filename or a module docstring. Nothing functional happens here.
- `ENVIRONMENT DIVISION.` is where external resources get declared, mainly files and datasets the program will read or write. Comparable to import statements for file/DB handles.
- `DATA DIVISION.` and `WORKING-STORAGE SECTION.` is where every variable in the whole program gets declared, up front, before any logic runs. The line `01 WS-COUNTER PIC 9(4) VALUE 0.` declares one variable called `WS-COUNTER`, a 4-digit number, starting at 0. Comparable to `counter = 0` in Python, except you cannot declare it anywhere else in the file, only here.
- `PROCEDURE DIVISION.` is where the actual logic lives, comparable to the body of `main()`. `DISPLAY WS-COUNTER.` prints the variable, comparable to `print(counter)`. `STOP RUN.` ends the program, comparable to `exit()` or `return` from `main`.

The big mental adjustment from C/Python: you cannot declare a variable inline where you first use it. Everything is declared in `DATA DIVISION` first, and there is no local scope inside functions, so effectively everything behaves like a global variable.

When reviewing code, skim past the first two divisions, go to `DATA DIVISION` to see what data exists, then go to `PROCEDURE DIVISION` to see what happens to it.

---

## 2. Include or import other code, "Copybooks"

COBOL has no `#include` or `import` keyword, but the `COPY` statement does the same job at compile time.

```cobol
COPY CUSTREC.
```

This is a copy-paste at compile time. The compiler finds a file called `CUSTREC` (a "copybook") and pastes its contents in right there, the same way a C `#include` pastes in a header file. It is almost always used to pull in a struct definition (a record layout), not logic.

```cobol
01 CUSTOMER-RECORD.
   COPY CUSTREC.
```

If the file `CUSTREC` contains:

```cobol
05 CUST-ID       PIC 9(9).
05 CUST-NAME     PIC X(30).
05 CUST-BALANCE  PIC 9(7)V99.
```

Then after compiling, `CUSTOMER-RECORD` effectively has those three fields as its members, exactly as if you had typed them there yourself.

Why it matters for review: if 50 programs `COPY` the same copybook, a bug or missing validation in that one shared file affects all 50 programs, similar to a vulnerable shared header used everywhere. Always go find and read the actual copybook file, do not assume field size or type from the name alone.

---

## 3. Declaring and initializing variables

Declaration happens in `DATA DIVISION`, not inline in your code. The format is: level number, name, type (`PIC`), optional starting value (`VALUE`).

```cobol
01 WS-COUNTER       PIC 9(4)      VALUE 0.
01 WS-NAME          PIC X(20)     VALUE SPACES.
01 WS-BALANCE       PIC 9(7)V99   VALUE 0.
```

Roughly equivalent to:
```python
counter = 0        # int, though fixed at 4 digits max
name = ""           # string, though fixed at 20 characters
balance = 0.0        # decimal, fixed at 7 digits + 2 decimals
```

`01` is the level number. It roughly means "this is a top level variable." COBOL uses level numbers to nest fields into structs, so `05`, `10`, etc, underneath a `01` are sub-fields of it, similar to nested struct members in C.

`PIC` is the type plus a fixed length, always:

| Symbol | Meaning | Example |
|---|---|---|
| `9` | numeric digit | `PIC 9(4)` is a 4 digit number, like an int but capped at exactly 4 digits |
| `X` | any character | `PIC X(20)` is a 20 character fixed string, like `char[20]` in C |
| `A` | letters only | `PIC A(10)` |
| `V` | an implied decimal point, not actually stored as a character | `PIC 9(7)V99` is 7 digits plus 2 decimal digits, stored as 9 raw digits total |

The `(n)` just means "repeat this symbol n times." `PIC X(8)` means the same as `PIC XXXXXXXX`, an 8 character field.

Security note: these are fixed size buffers. Writing more data into a field than it can hold truncates silently, no error and no crash, just corrupted or wrong data (for example, an account number getting cut off and matching someone else's account). This is COBOL's version of a buffer overflow adjacent bug, and it is the first thing to check when tracing input into an assignment.

Assignment is not `=`, it is `MOVE`:
```cobol
MOVE WS-INPUT TO WS-NAME.
```
This means the same as `name = input` in Python.

**Why the `WS-` prefix?** It is not a language rule, COBOL does not require it. It is just a naming convention almost every codebase follows, short for "Working Storage," meaning "this variable was declared in the `WORKING-STORAGE SECTION`." Since there is no local scope in COBOL and everything behaves like a global, the prefix is how developers keep track of where a variable came from just by reading its name. You will see other prefixes for the same reason, for example `LK-` for variables from the `LINKAGE SECTION` (external input), or `FD-` for fields from a `FILE SECTION` record. When reviewing code, the prefix is a quick way to tell if a variable is internal (`WS-`) or came from outside the program (`LK-`), without having to go look up the declaration.

---

## 4. Functions or procedures

COBOL does not have real functions with local scope. There are three different mechanisms, each matching a different thing you already know.

**a) Paragraphs, similar to a subroutine with no parameters, no return value, and no local scope**

```cobol
PROCEDURE DIVISION.
MAIN-LOGIC.
    PERFORM VALIDATE-INPUT
    PERFORM PROCESS-RECORD
    STOP RUN.

VALIDATE-INPUT.
    IF WS-AMOUNT < 0
        MOVE 'ERROR' TO WS-STATUS
    END-IF.

PROCESS-RECORD.
    ADD 1 TO WS-COUNTER.
```

`VALIDATE-INPUT` and `PROCESS-RECORD` are paragraphs, labeled blocks of code. `PERFORM VALIDATE-INPUT` jumps there, runs until the next paragraph label, then returns. There are no parameters and no return value, it just operates on the shared variables from `DATA DIVISION`. This is the closest thing to "calling a function" for logic within a single program.

**b) CALL, invoking a separate, separately compiled program, this is like a real function call with arguments**

```cobol
CALL 'SUBPGM' USING WS-INPUT, WS-OUTPUT.
```

This calls another whole COBOL program by name, passing variables to it. The called program receives them in its own `LINKAGE SECTION`, its parameter list. This is the actual trust boundary to trace in a review, similar to calling a function in another compiled module. By default the callee gets a direct reference to your memory (`BY REFERENCE`), so it can mutate your data.

**c) FUNCTION, built in library calls, similar to `str.upper()` or `len()`**

```cobol
COMPUTE WS-LEN = FUNCTION LENGTH(WS-NAME)
MOVE FUNCTION UPPER-CASE(WS-INPUT) TO WS-OUTPUT
```

These are built in utilities (string or math functions), not something a developer wrote. Rarely a vulnerability by itself, but check what gets fed into them.

---

## 5. Loops

There is no `for` or `while` keyword, it is all `PERFORM` variants.

Counted loop, similar to `for i in range(1, 11):`
```cobol
PERFORM VARYING WS-I FROM 1 BY 1 UNTIL WS-I > 10
    DISPLAY WS-I
END-PERFORM.
```

Conditional loop, similar to `while condition:`
```cobol
PERFORM UNTIL WS-EOF-FLAG = 'Y'
    READ CUSTOMER-FILE
        AT END MOVE 'Y' TO WS-EOF-FLAG
    END-READ
END-PERFORM.
```

Fixed repeat count, similar to `for _ in range(5):`
```cobol
PERFORM PROCESS-RECORD 5 TIMES.
```

`PERFORM` is doing double duty as both "call this paragraph" (section 4) and "loop" (this section), context tells you which one is meant.

---

## 6. REDEFINES, same memory read as a different type

Comparable to a C `union`, or reinterpreting the same block of bytes in Python via something like `struct.unpack`.

```cobol
01 WS-RAW-DATA              PIC X(20).
01 WS-NUMERIC-VIEW REDEFINES WS-RAW-DATA PIC 9(20).
```

`WS-RAW-DATA` and `WS-NUMERIC-VIEW` occupy the exact same 20 bytes of memory. Writing to one changes what you read from the other, they are just two different type interpretations of one block of bytes, with no copying involved.

Why it matters for review: if input validation is only written for the `X` (text) view, but the program later reads the same data through the `9` (numeric) view, or through a totally different record layout, that validation is skipped for the alternate view. It is a way for checks to get silently bypassed, similar to type confusion bugs.

---

## 7. Cursor, similar to a Python generator or `for row in query_results:`

COBOL variables are fixed and static, there is no list or array that can hold "however many rows the database happens to return." So to loop over SQL query results, you need a cursor, which works almost exactly like an iterator or generator in Python.

```cobol
EXEC SQL
    DECLARE CUST-CURSOR CURSOR FOR
    SELECT ACCT-ID, BALANCE FROM ACCOUNTS
    WHERE BRANCH-ID = :WS-BRANCH-ID
END-EXEC.

EXEC SQL OPEN CUST-CURSOR END-EXEC.

PERFORM UNTIL SQLCODE NOT = 0
    EXEC SQL FETCH CUST-CURSOR
        INTO :WS-ACCT-ID, :WS-BALANCE
    END-EXEC
    DISPLAY WS-ACCT-ID
END-PERFORM.

EXEC SQL CLOSE CUST-CURSOR END-EXEC.
```

Roughly equivalent to this Python:
```python
cursor = db.execute(query)          # DECLARE + OPEN
for row in cursor:                  # PERFORM UNTIL loop
    acct_id, balance = row          # FETCH INTO
    print(acct_id)
cursor.close()                      # CLOSE
```

Same lifecycle as a Python DB cursor: `DECLARE` writes the query, `OPEN` runs it, `FETCH` pulls one row at a time in a loop into fixed variables, `CLOSE` releases it when done.

Security notes:
- `:WS-BRANCH-ID`, with the colon prefix, is a bound parameter, equivalent to a parameterized query placeholder, this is safe.
- If the `SELECT` text is instead built by concatenating raw input into a string, then run with `EXEC SQL PREPARE FROM ...`, that is the COBOL equivalent of building a query with an f-string using raw user input, a classic SQL injection pattern.
- If `CLOSE` is missing on error paths, that is a resource leak, similar to never closing a database cursor or connection on an exception.

---

## 8. Quick reference table

| COBOL | Closest C/Python equivalent |
|---|---|
| IDENTIFICATION DIVISION | file header, module name |
| DATA DIVISION | all global variable declarations, up front |
| PROCEDURE DIVISION | the body of main() |
| LINKAGE SECTION | function parameters, or untrusted input from a caller |
| WORKING-STORAGE SECTION | global variables |
| COPY xyz | #include "xyz.h", or importing a shared struct |
| Copybook | shared header file, shared struct definitions |
| PIC X(20) | char[20], fixed size, silently truncates on overflow |
| MOVE a TO b | b = a |
| Paragraph plus PERFORM | subroutine call, no params, no locals, all globals |
| CALL 'X' USING ... | function call across a compiled module, with real parameters |
| FUNCTION UPPER-CASE(x) | x.upper(), a built in library call |
| PERFORM VARYING or UNTIL | a for loop or a while loop |
| REDEFINES | a C union, or reinterpreting the same bytes as another type |
| SQL Cursor | a Python DB-API cursor or generator |
| SQLCODE | a function return code, 0 is success, 100 is not found, negative is an error |

---

## 9. Red flag checklist for review

- [ ] Dynamic SQL built via string concatenation instead of bound variables, this is SQL injection
- [ ] Assignment into a fixed size field with no overflow handling, this is silent truncation
- [ ] An array indexed by unvalidated external input, this is out of bounds access
- [ ] No SQLCODE check after a SQL call, errors get silently ignored
- [ ] Input from LINKAGE SECTION used directly in SQL, file reads, or array indices
- [ ] REDEFINES letting validated data get re-read through an unvalidated view
- [ ] Hardcoded credentials in WORKING-STORAGE or a copybook
- [ ] A cursor or resource opened but never closed on error paths
- [ ] An authorization check done in one program but not re-checked after calling another
