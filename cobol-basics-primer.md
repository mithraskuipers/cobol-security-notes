# COBOL Basics: A Primer for Total Beginners

This primer builds on the original topics and adds the missing pieces that almost every beginner runs into once they start reading real COBOL programs. Each section explains the idea in plain language first, then shows a short example.

---

## 1. Arrays (the OCCURS clause)

Business programs are full of tables of data: a list of customers, a list of products, a list of daily totals. COBOL builds these tables using OCCURS.

```
01 WS-CUSTOMERS.
   05 WS-CUSTOMER OCCURS 100 TIMES.
      10 WS-CUST-ID     PIC 9(6).
      10 WS-CUST-NAME   PIC X(30).

01 WS-IDX PIC 9(3).
```

To read or change one entry, you point to it with an index:

```
MOVE 5 TO WS-IDX
DISPLAY WS-CUST-NAME(WS-IDX)
```

Things to remember as a beginner:

* Think of OCCURS as the COBOL word for "array."
* The first entry is number one, not zero. This trips up almost everyone who learned another language first.
* To step through every entry, you normally use `PERFORM VARYING`, which is COBOL's version of a counting loop.
* Sometimes the number of entries changes at runtime. `OCCURS DEPENDING ON` lets a table grow or shrink based on the value of another field, instead of always being a fixed size.

Tables show up almost immediately once a beginner moves past "hello world" programs, so this is genuinely one of the most important topics to learn early.

---

## 2. Level 88: Condition Names

This one confuses nearly every new COBOL programmer, mostly because it looks like it should be a variable but is not.

```
01 WS-EOF             PIC X VALUE "N".
   88 END-OF-FILE     VALUE "Y".
   88 NOT-END-OF-FILE VALUE "N".
```

A level 88 item does not hold its own storage. It is simply a name attached to a possible value of WS-EOF. Setting it and checking it looks like this:

```
SET END-OF-FILE TO TRUE

IF END-OF-FILE
    DISPLAY "We reached the end of the file"
END-IF
```

Under the hood, `SET END-OF-FILE TO TRUE` just moves "Y" into WS-EOF, and `IF END-OF-FILE` just checks whether WS-EOF equals "Y". The condition name is a readability tool: instead of writing `IF WS-EOF = "Y"` everywhere, you give that comparison a plain English name once and reuse it. Production COBOL code uses this pattern constantly, because it makes long programs far easier to follow.

---

## 3. REDEFINES

REDEFINES is one of COBOL's most distinctive features, and it often surprises programmers coming from other languages.

```
01 WS-DATE.
   05 WS-DATE-TEXT PIC X(8).

01 WS-DATE-PARTS REDEFINES WS-DATE.
   05 WS-YEAR  PIC X(4).
   05 WS-MONTH PIC X(2).
   05 WS-DAY   PIC X(2).
```

Both `WS-DATE` and `WS-DATE-PARTS` point at the exact same bytes in memory. They are simply two different ways of describing the same storage area, one as a single eight character block and one as three separate pieces. Change one and the other changes too, because there is really only one piece of memory underneath.

This comes up constantly when you need to:

* Break a record apart into meaningful pieces (like splitting a date field into year, month, and day)
* Work with binary record layouts
* Read communication buffers
* Handle VSAM records that are packed tightly together

---

## 4. USAGE: How Numbers Are Actually Stored

A PIC clause describes the shape of a number, but not always how it is stored in memory. That is the job of USAGE.

```
PIC 9(5)                 (plain digits, stored as readable text)
PIC 9(5) COMP             (a binary number, more compact)
PIC S9(9)V99 COMP-3       (packed decimal, signed, with two decimal places)
```

A few plain language notes:

* **DISPLAY** (the default) stores each digit as a normal readable character. It is easy to look at in a dump but takes more space.
* **COMP** stores the number in binary, the same way most other languages store integers. It takes less space and math runs faster on it.
* **COMP 3**, also called packed decimal, squeezes two digits into a single byte. It keeps exact decimal precision, which matters enormously for money.

This last point explains why financial systems almost always use packed decimal for currency fields. Binary floating point numbers can introduce tiny rounding errors, which is unacceptable when the number represents a dollar amount. Packed decimal avoids that problem entirely while still saving space compared to plain DISPLAY digits.

---

## 5. Reference Modification (Substrings)

This is COBOL's way of grabbing part of a text field, similar to slicing a string in Python or using memcpy in C.

```
MOVE WS-NAME(1:5) TO WS-FIRST
```

The format is `field(start position : length)`. So `WS-NAME(1:5)` means "starting at character one, take five characters." Position numbers start at one, just like with OCCURS.

Reference modification became a standard part of the language with the COBOL 85 standard, and it is used heavily in modern COBOL for parsing fixed length records and pulling apart text fields without writing a separate subroutine for every case. One helpful way to picture it: think of a data field as a strip of paper and reference modification as telling COBOL exactly where to cut and how long a piece to keep.

---

## 6. STRING and UNSTRING

MOVE copies data, but it does not combine or split text. STRING and UNSTRING handle that.

**STRING** joins several fields together into one:

```
STRING
    FIRST-NAME
    SPACE
    LAST-NAME
INTO FULL-NAME
END-STRING
```

**UNSTRING** does the opposite, breaking one field apart based on a delimiter:

```
UNSTRING FULL-NAME
    DELIMITED BY SPACE
    INTO FIRST LAST
END-UNSTRING
```

These two statements come up constantly in business applications, anywhere names, addresses, or codes need to be combined or split apart.

---

## 7. INSPECT

INSPECT is COBOL's tool for examining and adjusting text, without fully rebuilding the field the way STRING does.

Converting text to uppercase:

```
INSPECT WS-NAME
    CONVERTING "abcdefghijklmnopqrstuvwxyz"
               TO "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
```

INSPECT can also count how many times a character appears, or replace one character with another throughout a field. It is a common building block for cleaning up text data before further processing.

---

## 8. Intrinsic Functions

Modern COBOL compilers include a set of built in functions, and beginners often do not realize they exist because older textbooks predate them.

```
COMPUTE WS-LEN = FUNCTION LENGTH(WS-NAME)

MOVE FUNCTION CURRENT-DATE TO WS-DATE

MOVE FUNCTION UPPER-CASE(WS-NAME) TO WS-NAME
```

These functions cover common string, numeric, and date operations that used to require a separate subprogram to accomplish. Learning even a handful of the common ones (LENGTH, UPPER CASE, CURRENT DATE, NUMVAL) will save a lot of code.

---

## 9. Scope Terminators

Older COBOL used a period to end a block of logic, which caused a lot of subtle bugs because a misplaced period could silently end an IF statement early. Modern COBOL solves this with explicit scope terminators.

Old style:

```
IF WS-AMOUNT > 100
    DISPLAY "Large amount"
```

Modern style:

```
IF WS-AMOUNT > 100
    DISPLAY "Large amount"
END-IF
```

The same idea applies to other statements, each with its own closing keyword: `END-READ`, `END-STRING`, `END-EVALUATE`, `END-PERFORM`, `END-SEARCH`, `END-CALL`, and so on. Scope terminators were introduced with the COBOL 85 standard and make nested logic far easier to read correctly, since every block clearly shows where it ends.

---

## 10. SEARCH

Once you understand OCCURS, SEARCH is the natural next step: it looks through a table for a matching entry instead of you writing a manual loop.

```
SEARCH CUSTOMER-TABLE
    AT END
        DISPLAY "Not found"
    WHEN CUSTOMER-ID(IDX) = TARGET-ID
        DISPLAY "Found"
END-SEARCH
```

There is also `SEARCH ALL`, which performs a binary search instead of checking every entry one at a time. Binary search is much faster on large tables, but it requires the table to already be sorted by the field you are searching on.

---

## 11. File Organizations: Sequential, Indexed, and Relative

New COBOL programmers are often surprised by how much thought goes into file handling. There are three major file organizations, each suited to a different access pattern:

* **Sequential**: Records are read in order, one after another, from start to finish. Good for processing an entire file, like a nightly batch job.
* **Indexed** (often stored as VSAM KSDS on IBM mainframes): Records can be looked up directly by a key, similar to looking up a row in a database table by its primary key.
* **Relative**: Records are accessed by their position number in the file, like looking up item number 42 directly.

This is one of the reasons COBOL's file handling looks more elaborate than what you might see in a modern scripting language: the language was designed to work efficiently with large volumes of business data on physical storage, long before general purpose databases were common.

---

## 12. Fixed Length Records

This idea is a major conceptual shift for anyone coming from JSON, XML, CSV, or general purpose objects.

In most modern formats, a record can be almost any length, and the boundaries between fields are marked with punctuation like commas or quotes. COBOL usually does the opposite: every record is an exact number of bytes, and every field inside it occupies an exact position.

```
123456JOHN SMITH                  000012345
```

There is no comma and no separator anywhere in that line. The program simply knows that characters one through six are the customer ID, the next thirty characters are the name, and so on, because the PIC clauses in the record layout define those exact positions and sizes. This is why so much COBOL code, and so much COBOL documentation, is concerned with precise record layouts: get one field's size wrong, and every field after it in the record will be misread.

---

## A note on "Functions" in older COBOL

COBOL originally had no true language level functions the way C or Python do. The closest equivalent was a paragraph invoked with PERFORM, which behaves more like calling a piece of code inline than calling a separate function with its own return value. Later standards added two things that, together, cover most of what functions do in other languages:

* **Intrinsic functions**, built directly into the language (see section 8 above)
* **Subprograms**, separate compiled units called with `CALL`, which can accept parameters and pass results back

Understanding this history helps explain why a lot of older COBOL codebases are organized the way they are: long programs built from many PERFORM paragraphs, with separate CALLed subprograms reserved for logic that truly needed to be reusable across different programs.

---

## Summary

The original primer covered the basics well. These additions round it out with the features a new COBOL developer is almost guaranteed to run into once they start reading or maintaining real production code: arrays, condition names, REDEFINES, storage formats, string handling, functions, scope terminators, searching, file organizations, and the fixed length record model that shapes so much of how COBOL programs are written.
