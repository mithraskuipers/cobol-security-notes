# Safe COBOL Programming: A Beginner's Guide to Defensive Coding

You're right that the instinct transfers from C: COBOL is an old language, fairly low level, with very few automatic safety nets. It won't stop you from reading garbage, overflowing a field, or writing to a file that failed to open. It will just do exactly what you told it to, even if that's wrong. This guide walks through the main places that bites people, roughly in the order you'd hit them as a beginner.

## 1. Declaring and initializing variables

### 1.1 Every variable needs a `PIC` (picture) clause

In COBOL, all data is declared in the `WORKING-STORAGE SECTION` with a **level number**, a **name**, and a **PIC clause** that defines its shape and type:

```cobol
WORKING-STORAGE SECTION.
01  WS-CUSTOMER-NAME     PIC X(30).   *> 30 character alphanumeric field
01  WS-BALANCE            PIC 9(7)V99. *> 7 digits, implied 2 decimal places
01  WS-COUNT              PIC 9(4).    *> 4 digit unsigned number
```

`PIC X` = alphanumeric/text, `PIC 9` = numeric digits, `PIC S9` = signed numeric, `V` = implied decimal point (not actually stored). Getting the picture clause wrong is like declaring the wrong type in C: the compiler won't catch a `PIC 9(4)` that's too small for the value you're about to put in it at runtime.

### 1.2 Uninitialized fields are **not** guaranteed to be zero or space

This is the big one, and it maps directly to your C intuition. Unless you give a field a `VALUE` clause, its starting content is **undefined**. It may contain leftover bytes from whatever was in that memory before, especially in reused storage.

```cobol
01  WS-COUNT              PIC 9(4).          *> undefined content until first MOVE
01  WS-COUNT-SAFE         PIC 9(4) VALUE ZERO. *> always starts at 0000
01  WS-FLAG               PIC X     VALUE SPACE.
01  WS-TOTAL              PIC 9(9)V99 VALUE ZEROS.
```

**Always add an explicit `VALUE` clause** to every working storage item you'll read before you write to it, the same way you'd never trust an uninitialized `int` in C. This matters even more in COBOL because:

- Programs are often run again or called repeatedly (batch loops, CICS transactions) without the runtime clearing storage between calls, so an "uninitialized" field can actually contain a stale value from the *previous* invocation.
- Adding a field to a numeric computation while it holds garbage (bytes that are not numeric in a numeric field) can cause an abend rather than just a wrong answer.

```cobol
*> Common source of bugs: forgetting to reset an accumulator between records
01  WS-RUNNING-TOTAL      PIC 9(9)V99 VALUE ZEROS.

PROCESS-RECORD.
    ADD WS-TRANS-AMOUNT TO WS-RUNNING-TOTAL.
    *> if you never reset WS-RUNNING-TOTAL to zero at the right point,
    *> it silently carries totals across records/batches it shouldn't
```

### 1.3 `INITIALIZE` resets a whole record, not just one field

For group items (records made of several fields), use `INITIALIZE` rather than trying to `MOVE` blanks/zeros to each subordinate field by hand. It's less prone to error, and it automatically applies the right default (spaces for alphanumeric, zeros for numeric) per field:

```cobol
01  WS-CUSTOMER-RECORD.
    05  WS-CUST-ID        PIC 9(6).
    05  WS-CUST-NAME      PIC X(30).
    05  WS-CUST-BALANCE   PIC 9(7)V99.

PROCEDURE DIVISION.
    INITIALIZE WS-CUSTOMER-RECORD.
    *> WS-CUST-ID = 000000, WS-CUST-NAME = spaces, WS-CUST-BALANCE = 0000000.00
```

## 2. `MOVE` is not just "assignment": it can silently truncate

`MOVE` looks like `=` in C, but it doesn't behave like a wholesale copy. It fits the source into the destination's picture clause, truncating or padding as needed, **without warning you**.

```cobol
01  WS-SHORT-NAME         PIC X(5).
01  WS-FULL-NAME          PIC X(30) VALUE "CHRISTOPHERSON".

PROCEDURE DIVISION.
    MOVE WS-FULL-NAME TO WS-SHORT-NAME.
    *> WS-SHORT-NAME now contains "CHRIS", silently truncated, no error, no warning
```

Numeric moves have the same trap, but on the *high order* (left) side instead:

```cobol
01  WS-BIG-NUMBER         PIC 9(9) VALUE 123456789.
01  WS-SMALL-NUMBER       PIC 9(4).

PROCEDURE DIVISION.
    MOVE WS-BIG-NUMBER TO WS-SMALL-NUMBER.
    *> WS-SMALL-NUMBER = 6789, the leading digits are silently dropped
```

**Mitigation:** size destination fields generously and deliberately, and where a mismatch would be a real bug (not just harmless truncation), check lengths/values before moving, e.g. compare `FUNCTION LENGTH` of the source against the destination's defined size, or validate numeric ranges before assignment.

### 2.1 Mixing numeric and alphanumeric carelessly

Moving alphanumeric data into a numeric field (or vice versa) doesn't do a type conversion the way you might expect. It moves byte by byte according to COBOL's rules, and if the bytes in a numeric field turn out not to be valid digits, arithmetic on that field can **abend the program** (a runtime crash), not just produce a wrong number:

```cobol
01  WS-INPUT-FIELD        PIC X(4).       *> raw text from a screen or file
01  WS-QUANTITY           PIC 9(4).

PROCEDURE DIVISION.
    MOVE WS-INPUT-FIELD TO WS-QUANTITY.
    *> if WS-INPUT-FIELD contains "12AB" instead of digits, WS-QUANTITY now
    *> holds invalid ("not numeric") data — and the next ADD/COMPUTE on it
    *> can crash the program at runtime
```

**Always validate untrusted input is actually numeric before treating it as numeric:**

```cobol
    IF WS-INPUT-FIELD IS NUMERIC
        MOVE WS-INPUT-FIELD TO WS-QUANTITY
    ELSE
        DISPLAY "Invalid quantity input, rejecting record"
        PERFORM REJECT-RECORD
    END-IF.
```

`IS NUMERIC` is one of the most important defensive checks in COBOL. Use it on every field that came from outside the program (a screen, a file, a parameter) before you do arithmetic on it or embed it in something structured, including SQL (see the companion SQL injection document).

## 3. Arithmetic can overflow silently: use `ON SIZE ERROR`

Just like unchecked integer overflow in C, `COMPUTE`/`ADD`/`SUBTRACT`/`MULTIPLY`/`DIVIDE` will happily overflow a field's picture clause and truncate the result unless you tell it to check:

```cobol
01  WS-TOTAL              PIC 9(4) VALUE ZERO.   *> max value 9999

PROCEDURE DIVISION.
    ADD 500 TO WS-TOTAL.
    ADD 9999 TO WS-TOTAL
        ON SIZE ERROR
            DISPLAY "Overflow adding to WS-TOTAL"
            PERFORM ERROR-ROUTINE
    END-ADD.
```

Without `ON SIZE ERROR`, the result of an overflowing calculation is undefined/truncated per the compiler, and your program keeps running with a wrong number instead of stopping to tell you something went wrong. Also always guard division, since dividing by a field that might be zero will abend:

```cobol
    IF WS-DIVISOR NOT = ZERO
        COMPUTE WS-RESULT = WS-DIVIDEND / WS-DIVISOR
    ELSE
        DISPLAY "Cannot divide by zero"
    END-IF.
```

## 4. Never assume a file operation succeeded: check `FILE STATUS`

This is the direct COBOL analogue of checking a return code / `errno` after a C library call, and it's just as easy to skip and just as costly when you do. Every file gets its own two character status field, checked after **every** `OPEN`, `READ`, `WRITE`, `REWRITE`, `DELETE`, `START`, and `CLOSE`:

```cobol
ENVIRONMENT DIVISION.
INPUT-OUTPUT SECTION.
FILE-CONTROL.
    SELECT CUSTOMER-FILE ASSIGN TO "CUSTOMER.DAT"
        ORGANIZATION IS SEQUENTIAL
        FILE STATUS IS WS-CUST-FILE-STATUS.

DATA DIVISION.
WORKING-STORAGE SECTION.
01  WS-CUST-FILE-STATUS   PIC X(2).
    88  FILE-OK           VALUE "00".
    88  END-OF-FILE       VALUE "10".
    88  FILE-NOT-FOUND    VALUE "35".

PROCEDURE DIVISION.
    OPEN INPUT CUSTOMER-FILE
    IF NOT FILE-OK
        DISPLAY "Could not open CUSTOMER-FILE, status: " WS-CUST-FILE-STATUS
        PERFORM ABORT-PROGRAM
    END-IF.

    READ CUSTOMER-FILE
        AT END
            SET END-OF-FILE TO TRUE
        NOT AT END
            PERFORM PROCESS-CUSTOMER-RECORD
    END-READ.
```

Skipping this check is exactly like ignoring `fopen`'s `NULL` return in C and reading from the file handle anyway: the very next `READ`/`WRITE` against a file that never actually opened will either abend or silently do nothing useful, and you'll be debugging the *symptom* several statements later instead of the actual cause.


Common status codes worth knowing: `00` success, `10` end of file reached, `22` duplicate key, `23` record not found, `35` file not found, `9x`/`3x` various errors specific to the environment. Wrap them in `88` level condition names (as above) so your `IF`/`EVALUATE` logic reads like English instead of magic two character codes.

## 5. Don't blindly trust received input: validate before use

Any data coming from outside the program's own logic, whether a screen field, a batch record, a parameter passed from another program, or a database read, should be treated the way you'd treat data from `scanf`/`argv` in C: **not trusted until checked.**

```cobol
01  WS-INPUT-AGE          PIC X(3).     *> raw input, could be anything
01  WS-VALID-AGE          PIC 9(3).

PROCEDURE DIVISION.
    IF WS-INPUT-AGE IS NUMERIC
        MOVE WS-INPUT-AGE TO WS-VALID-AGE
        IF WS-VALID-AGE > 150
            DISPLAY "Age out of plausible range"
            PERFORM REJECT-INPUT
        END-IF
    ELSE
        DISPLAY "Age entered is not numeric"
        PERFORM REJECT-INPUT
    END-IF.
```

Checklist for anything received from outside the program:

- **Type check**: `IS NUMERIC` / `IS ALPHABETIC` before treating a field as that type.
- **Range check**: is the value plausible (age 0–150, not -4 or 9999)?
- **Length/size check**: did the source actually provide as much data as you're about to read out of it, especially with variable length records?
- **Existence check**: for lookups (a customer ID, an account number), confirm a matching record was actually found before you use fields from it. Don't assume the last successful read's data is still meaningful after a failed one.
- **Never concatenate raw received input directly into something that will be interpreted later.** Dynamically built SQL text is the classic case (see the companion `sql-injection-in-cobol.md` document), but the same logic applies to dynamically built file names, command strings, or report headers.

## 6. Tables (arrays): check subscripts before you use them

COBOL arrays are declared with `OCCURS`, and — like raw C arrays — indexing outside the declared bounds is **undefined behavior**, not a caught exception, unless you've turned on runtime subscript checking (a compiler option, not the default in many environments):

```cobol
01  WS-MONTH-TABLE.
    05  WS-MONTH-AMOUNT   OCCURS 12 TIMES PIC 9(7)V99.

01  WS-MONTH-INDEX        PIC 9(2).

PROCEDURE DIVISION.
    *> WS-MONTH-INDEX came from user input or a calculation — validate first
    IF WS-MONTH-INDEX >= 1 AND WS-MONTH-INDEX <= 12
        ADD WS-AMOUNT TO WS-MONTH-AMOUNT(WS-MONTH-INDEX)
    ELSE
        DISPLAY "Invalid month index: " WS-MONTH-INDEX
    END-IF.
```

Some compilers offer a `SSRANGE` (subscript range checking) compile option — turn it on during development/testing even if it's disabled for production performance reasons, the same way you'd run a C project under ASan/valgrind during development.

## 7. `STRING` and `UNSTRING`: watch for overflow, use `ON OVERFLOW`

`STRING` (concatenation) and `UNSTRING` (splitting) can overrun the destination field if the combined data is longer than the target — again, silently, unless you check:

```cobol
01  WS-FULL-NAME          PIC X(20).
01  WS-FIRST              PIC X(15) VALUE "Bartholomew".
01  WS-LAST               PIC X(15) VALUE "Winterbottom".

PROCEDURE DIVISION.
    STRING
        WS-FIRST  DELIMITED BY SPACE
        " "       DELIMITED BY SIZE
        WS-LAST   DELIMITED BY SPACE
        INTO WS-FULL-NAME
        ON OVERFLOW
            DISPLAY "Name too long for WS-FULL-NAME, truncated"
    END-STRING.
```

Without `ON OVERFLOW`, the excess characters are simply dropped with no indication anything went wrong — you'll find out much later when a report or downstream system shows truncated data and nobody knows why.

## 8. `REDEFINES` — be careful reinterpreting the same bytes

`REDEFINES` lets you overlay a different picture clause on the same storage — powerful, but it's the COBOL equivalent of a C union or a raw pointer cast: **whatever you last wrote determines what's actually in there**, and reading it back through a different `REDEFINES` view can produce garbage if you're not careful about which "view" is currently valid:

```cobol
01  WS-RECORD-DATA.
    05  WS-AMOUNT-NUM     PIC 9(7)V99.
01  WS-RECORD-ALT REDEFINES WS-RECORD-DATA.
    05  WS-AMOUNT-TEXT    PIC X(9).
```

Only read through `WS-AMOUNT-TEXT` if you know the last thing written was meant to be read as text, and vice versa — the compiler won't stop you from reading the wrong interpretation, it'll just hand you whatever bytes are there reinterpreted according to the new picture clause.

## 9. Calling other programs / SQL: check the return code every time

Whether it's `CALL` to another COBOL subprogram, or `EXEC SQL` against a database, always check the outcome before trusting the results — don't assume success:

```cobol
    EXEC SQL
        SELECT BALANCE INTO :WS-BALANCE
        FROM ACCOUNTS WHERE ACCT_ID = :WS-ACCT-ID
    END-EXEC.

    EVALUATE SQLCODE
        WHEN 0
            PERFORM PROCESS-BALANCE
        WHEN 100
            DISPLAY "No matching account found"
        WHEN OTHER
            DISPLAY "SQL error: " SQLCODE
            PERFORM ERROR-ROUTINE
    END-EVALUATE.
```

If you skip this and just barrel ahead to use `WS-BALANCE`, an error or "no rows found" condition leaves that field holding whatever it held before the query — which you might mistake for a real (and wrong) balance.

## 10. Quick defensive checklist

| Concern | C analogy | COBOL defense |
|---|---|---|
| Uninitialized variable | Uninitialized `int`/pointer | `VALUE` clause or `INITIALIZE` on every working-storage item |
| Truncating assignment | Narrowing cast | Size destination fields deliberately; check lengths before `MOVE` |
| Type confusion | Treating `char*` as `int*` | `IS NUMERIC` / `IS ALPHABETIC` before using a field as that type |
| Integer overflow | Unchecked overflow (UB) | `ON SIZE ERROR` on every arithmetic statement |
| Divide by zero | Undefined/crash | Check divisor `NOT = ZERO` before dividing |
| Unchecked syscall (`fopen`, `read`) | `errno`/return code | `FILE STATUS` checked after every file operation |
| Untrusted input | Unvalidated `scanf`/`argv` | Type, range, and length checks before use — never trust it |
| Out-of-bounds array access | Buffer overrun | Validate subscripts against `OCCURS` bounds; enable `SSRANGE` in dev |
| Buffer overflow on concat | `strcpy`/`strcat` overrun | `ON OVERFLOW` on `STRING`/`UNSTRING` |
| Aliased memory reinterpretation | `union`/pointer cast | Know which `REDEFINES` view is currently valid before reading |
| Unchecked function/library call | Ignoring return value | Check `SQLCODE` / subprogram return codes before trusting results |

The theme running through all of it: **COBOL will do exactly what the statement says, with no implicit safety checks**, so almost every defensive habit from C — check before you trust, validate before you use, confirm before you assume success — transfers directly. The syntax is unfamiliar, but the discipline is the same one you already have.
