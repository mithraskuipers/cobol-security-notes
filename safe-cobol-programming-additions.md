# Additions to the Safe COBOL Programming Guide

This expands the review notes into a document you can merge directly into the guide. I checked the suggestions against IBM's current Enterprise COBOL documentation and support pages, corrected a couple of details, and filled in specifics that were missing (option syntax, version availability, and what each check actually catches).

## 11. Let the compiler help you

COBOL has fewer built in runtime safety checks than modern languages, but the Enterprise COBOL compiler can generate many of them for you. IBM's own migration guidance recommends compiling with these options during unit testing, then recompiling without most of them for production once the application has passed testing, since the checks carry a real performance cost.

| Option | Purpose | Introduced |
|---|---|---|
| SSRANGE | Detects out of range table subscripts, reference modification, and some address calculations | Long standing, all recent releases |
| NUMCHECK | Detects invalid PACKED DECIMAL, zoned DISPLAY, and BINARY/COMP data before it reaches arithmetic | Enterprise COBOL V5.2, V6.1, V6.2 |
| INITCHECK | Performs static analysis and warns about data items that may be used before they are initialized | Enterprise COBOL V6.2 (also backported to V6.1 by PTF) |
| PARMCHECK | Detects mismatches between the size of arguments a calling program passes and the size the called program expects | Enterprise COBOL V6.1 (April 2017 PTF), GA in V6.2 |

IBM's own migration material recommends a two stage approach when bringing an existing application forward: compile every program with SSRANGE, NUMCHECK, PARMCHECK, and INITCHECK together with OPT(0) for the initial round of testing, since OPT(0) keeps the generated code easiest to debug and compiles fastest, then inspect the listings for INITCHECK warnings and rerun the checked build against the regression suite before removing the checks for production.

Worth calling out for anyone new to this: NUMCHECK is not free even by the standards of the other checks. Because BINARY, PACKED DECIMAL, and DISPLAY numeric fields are used far more often in typical business logic than table subscripts are, IBM's own guidance notes that the runtime cost of NUMCHECK tends to be noticeably higher than SSRANGE, particularly when checking all three data types at once. A March 2019 service update reduced the number of redundant checks NUMCHECK inserts, but the option is still something you turn on for testing and weigh carefully before leaving on in production.

## 2. Expand SSRANGE

The original note that SSRANGE should be enabled during development undersells what it actually covers. Beyond simple subscript bounds checking, SSRANGE also validates:

- Reference modification, meaning expressions like `FIELD-NAME(START:LENGTH)`
- Variable length items, including ODO tables
- Certain address calculations that would otherwise read or write outside the intended storage area

Newer compiler releases added suboptions that let a program continue past an out of range condition with a message instead of an abend, and that allow a zero length reference modification to proceed without a diagnostic, both intended to ease migration of older programs that relied on the previous, laxer behavior. If you are working on inherited code, check which SSRANGE suboptions are in effect before assuming a clean compile means clean bounds checking.

## 3. Add a NUMCHECK subsection

NUMCHECK inserts checks that behave like `IS NUMERIC` for packed and zoned data, and like `ON SIZE ERROR` for binary data, into every statement where a data item of the relevant type is used as a sending operand. When a check fails, the compiler can either raise a runtime message or an abend, depending on the suboption you choose (`NUMCHECK(*,MSG)` versus `NUMCHECK(*,ABD)`).

The value of this is that it moves the failure earlier and makes it diagnosable. Without NUMCHECK, corrupted packed decimal data typically surfaces later as an S0C7 data exception at the point some unrelated arithmetic statement finally touches it, which can be a long way from the code that actually caused the corruption.

## 4. Packed decimal and binary fields are not human readable

The guide so far focuses heavily on DISPLAY numerics, but production COBOL leans on COMP, COMP 3, BINARY, and PACKED DECIMAL for anything performance sensitive. These formats pack digits into nibbles or store values as raw binary, so the bytes in storage do not look like the number they represent, and a stray MOVE of non numeric data into one of these fields will not fail immediately. The corruption sits quietly until an arithmetic statement finally touches the field, at which point you get a data exception, commonly an S0C7 on IBM mainframes, in a completely different part of the program from where the bad data was written. This is exactly the gap NUMCHECK is designed to close.

## 5. Don't ignore warnings

This deserves its own callout because it is such a common failure mode on long lived COBOL systems: a codebase accumulates hundreds of compiler warnings over the years, new developers learn that warnings are just noise, and a real defect eventually hides among them. Treat warnings about truncation, unreachable code, incompatible MOVE operations, or possibly uninitialized data as defects until you have specifically confirmed otherwise.

## 6. Prefer EVALUATE over deeply nested IF

Not a safety issue in the strict sense, but a maintainability one that leads to safety issues downstream. Deeply nested IF statements are hard to reason about and easy to modify incorrectly. `EVALUATE TRUE` with a `WHEN` clause per condition and a `WHEN OTHER` catch all reads more like a decision table and is much easier to verify against the requirements it is implementing.

## 7. Copybooks

This is probably the single largest source of real world defects in large COBOL systems, and the original guide does not mention it. Nearly every production COBOL program pulls its record layouts in through `COPY` statements rather than defining them locally. That has two consequences worth stating explicitly:

- Never redefine a copybook's layout locally in a way that diverges from the shared definition. If the data does not match, fix the copybook or use a separate layout, do not patch around it in one program.
- A change to a copybook affects every program that includes it. Before editing one, find every program that copies it and treat the change as a cross program release, not a local edit.

Centralizing record layouts is the whole point of copybooks, so any practice that quietly bypasses that centralization reintroduces the exact class of bug copybooks exist to prevent.

## 8. Fixed length fields, not null terminated strings

Programmers coming from C tend to assume a string ends at a terminator character. COBOL alphanumeric fields do not work that way: `PIC X(20)` is always exactly 20 bytes, full stop. `MOVE "ABC" TO WS-NAME` for a 20 byte field stores `ABC` followed by seventeen trailing spaces, not `ABC` followed by a terminator. Comparisons, concatenations, and length calculations all need to account for this padding, which is a frequent source of surprise for anyone new to the language.

## 9. LOW-VALUES and HIGH-VALUES

Many mainframe programs initialize records with `LOW-VALUES` or `HIGH-VALUES` rather than `SPACES` or `ZEROES`, often because a downstream sort, index, or comparison relies on the specific binary value (X'00' or X'FF') rather than a printable character. If you are reading inherited code, do not assume every initialization is a stylistic choice; it may be load bearing for how the data sorts or compares elsewhere.

## 10. Use 88 level condition names more

The guide currently has a single example of this. It is worth expanding because condition names are one of COBOL's better self documenting features. Instead of scattering literal comparisons like `IF WS-FLAG = "Y"` throughout a program, declare the condition once:

```
88 VALID-CUSTOMER VALUE "Y".
```

and then write `IF VALID-CUSTOMER`. The intent is stated once at the declaration and every use site reads as what the check means rather than what value it happens to compare against, which also means a later change to the underlying value only has to happen in one place.

## New chapter: common beginner mistakes

A dedicated pitfalls chapter is worth adding because these specific mistakes show up in nearly every new COBOL programmer's early work:

- Forgetting `END-IF` and having a later statement silently fall inside the wrong scope
- Assuming `MOVE` performs type conversion the way an assignment would in other languages
- Assuming alphanumeric fields are variable length
- Assuming arithmetic results round automatically rather than truncating
- Forgetting to reset accumulators between runs or between loop iterations
- Checking `FILE STATUS` only after `OPEN` instead of after every I/O operation
- Trusting `SQLCODE = 0` left over from a previous SQL statement rather than checking it after the statement that matters
- Using `REDEFINES` without fully understanding which layout is actually active for a given record
- Forgetting `AT END` after `READ`
- Assuming `OCCURS` table indexes start at 0, when COBOL tables are 1 indexed

## Overall assessment

The original guide is strong: good analogies for programmers coming from C, practical examples, and a solid emphasis on defensive programming. Its main gap was that it covered the language itself well but only lightly touched the modern Enterprise COBOL toolchain. Adding compiler assisted safety (SSRANGE, NUMCHECK, INITCHECK, PARMCHECK), copybook discipline, packed decimal pitfalls, and a dedicated common mistakes chapter closes that gap and brings it closer to what an experienced mainframe team would actually hand a new hire.

### Sources

- IBM, *Enterprise COBOL for z/OS Customization Guide*, compiler option reference (SSRANGE, NUMCHECK, INITCHECK, PARMCHECK sections)
- IBM Support, "Changes to NUMCHECK in the Enterprise COBOL V6.2 March 2019 PTF"
- IBM, "Checking for invalid COBOL data and invalid COBOL programs" (Enterprise COBOL for z/OS documentation)
- IBM APAR PI78089, new function adding the PARMCHECK compiler option
- IBM, *Migrating to IBM Enterprise COBOL 6* guidance on the two stage testing approach with SSRANGE, NUMCHECK, PARMCHECK, and INITCHECK
