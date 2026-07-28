# A "Top 10" for COBOL Security Risks (Unofficial)

## Important caveat first

There is **no official OWASP Top 10 for COBOL**. OWASP's own Top 10 project covers general web application risks, and OWASP maintains a handful of other official lists (API Security Top 10, Top 10 for LLM Applications, Mobile Top 10), but COBOL isn't one of them.

What exists instead is a scattering of vendor and community material — static-analysis vendors, mainframe security blogs, training providers — that each describe COBOL's most common security weaknesses, usually explicitly modeled on the OWASP Top 10 format. This document synthesizes that material into a single ranked list. Treat it as **a community-style compilation, not an OWASP-endorsed standard** — there's no consensus body ranking these the way there is for the real Top 10.

Sources drawn on for this list include a COBOL-specific security guide from static-analysis vendor Kiuwan, mainframe risk write-ups from Tripwire/31Wedge, a mainframe security tutorial from MainframeMaster, a CISA-listed NICCS training course on COBOL mainframe threats, and Kiuwan's separate piece on COBOL/RPG memory-safety issues.

---

## 1. SQL Injection (dynamic SQL)

The best-documented COBOL vulnerability class, and the one with the clearest historical vendor coverage. <cite index="28-1">COBOL applications often use embedded SQL to talk to databases, and when those queries are built dynamically from external input — user-submitted form data or batch input files — without sufficient sanitization, they become highly vulnerable to SQL injection; a program that concatenates an account number straight into a query string can be manipulated with input like `' OR '1'='1` to expose every record.</cite> See the companion `sql-injection-in-cobol.md` document for full examples.

## 2. Insufficient input validation generally

SQL injection is really a special case of a broader problem: COBOL programs frequently trust input without checking it. <cite index="33-1">Every piece of data coming from outside a program — keyed input, files, parameters from other programs, or CICS commareas — should be validated before use, since invalid input can cause wrong results, injection attacks, or unstable behavior, and validation should include checking length, type, and range.</cite> This is covered in depth in the companion `safe-cobol-programming.md` document.

## 3. Buffer/field overflows from weak string handling

COBOL doesn't have the memory-safety tooling of modern languages, and its string operations are correspondingly riskier. <cite index="28-1">COBOL's string-handling functions are limited compared to modern languages, increasing the risk of buffer overflows or unexpected behavior when handling input, and programs that don't validate input may accept overly long or malformed fields, leading to memory corruption, crashes, or unintended branching.</cite> This risk gets worse, not better, in more modern COBOL dialects: <cite index="34-1">recent COBOL versions support dynamic ("heap") memory allocation and pointer arithmetic, which reopens the same class of buffer-overflow issues found in C, and dynamic memory allocated via routines like CICS GETMAIN can be misused — for example if a GETMAIN is never matched with a FREEMAIN, leaking storage that can expose sensitive information.</cite>

## 4. Privilege escalation via batch jobs, JCL, and scripts

<cite index="4-1">Privilege escalation happens when a user gains higher access rights than intended, often through flaws in application logic, system misconfiguration, or leftover test routines in production COBOL applications — for instance, a poorly secured batch job might run under elevated privileges, letting a user inject unauthorized commands.</cite> This is distinct from a web app's usual privilege-escalation story because the "commands" here are often JCL control statements or parameters, not HTTP requests.

## 5. Hardcoded / embedded credentials in JCL and config files

<cite index="4-1">Older COBOL applications sometimes embed administrative credentials directly inside JCL scripts or configuration files, which can be exploited if those files are ever exposed — and systems lacking proper separation between development and production environments risk developers accessing sensitive operations unintentionally or maliciously.</cite>

## 6. Weak or outdated authentication / access control

<cite index="30-1">Weak authentication and outdated access control methods expose COBOL systems to unauthorized-access risk.</cite> On IBM mainframes this usually means the interaction between the COBOL program and the external security manager: <cite index="33-1">on z/OS, RACF controls who can log on and which programs, datasets, and CICS transactions a user can run — the COBOL program itself doesn't bypass RACF, so if a user isn't authorized for a dataset, the OPEN simply fails — and developers are expected to request only the access their program actually needs (least privilege), adding their own authorization checks before sensitive operations where appropriate.</cite> A COBOL program that assumes RACF (or an equivalent) is correctly configured, without any of its own defense-in-depth checks, inherits every weakness of that external configuration.

## 7. Insecure / unencrypted legacy transport protocols

Mainframe applications often still rely on decades-old file-transfer and terminal protocols. <cite index="30-1">Legacy communication protocols like FTP and TN3270 transmit sensitive data — including credentials — without encryption, increasing vulnerability</cite>, and <cite index="29-1">if an exposed FTP service is compromised, an attacker can upload a malicious JCL program, which — given execute permission and sufficient privileges — can run arbitrary commands to infiltrate the mainframe server.</cite>

## 8. Weak or missing cryptography, unencrypted communications, and race conditions

A CISA-listed training course targeted specifically at COBOL mainframe security frames the field's core risk categories as <cite index="35-1">SQL injection, command injection, integer overflow, weak cryptography, unencrypted communications, and race conditions</cite> — the last three of which are frequently under-discussed relative to injection flaws, but matter just as much in transaction-processing systems handling financial or personal data.

## 9. Poor / overly verbose error handling (information disclosure)

<cite index="28-1">Error handling in legacy COBOL code is often minimal or entirely absent, and when errors do occur they can dump detailed system messages to the screen or logs, exposing file paths, user roles, or stack traces.</cite> This is the mainframe analogue of a web app leaking stack traces to end users — it hands an attacker a map of internal structure for free.

## 10. Integer overflow / unchecked arithmetic

Called out explicitly alongside injection and cryptography issues in dedicated COBOL threat-modeling material: <cite index="35-1">integer overflow is one of the named common security issues affecting the confidentiality, integrity, and availability of COBOL programs on mainframes.</cite> Unlike a crash-prone language, silent overflow in COBOL's fixed-width numeric fields can quietly corrupt a financial calculation rather than obviously failing — see the `ON SIZE ERROR` discussion in the companion `safe-cobol-programming.md` document.

---

## A dissenting view worth knowing about

Not everyone in the mainframe world agrees these risks map cleanly onto "modern" vulnerability classes. On an older mainframe systems forum, one practitioner pushed back on applying web-style threat models to COBOL/CICS wholesale: <cite index="37-1">"the mainframe, at least with standard COBOL and CICS, is not a stack-based architecture, so if you are thinking about junk like buffer overruns, code injection, cross-site scripting and other workstation-based nonsense, it probably won't happen in your code."</cite>

This view is worth flagging for balance, but it's largely outdated relative to the more recent sources above — it predates the shift toward web/mobile front-ends sitting in front of mainframe transactions, dynamic SQL becoming common, and newer COBOL dialects adding pointer arithmetic and heap allocation, all of which reintroduce exactly the classes of risk that quote dismisses.

## Summary table

| # | Risk | Nearest OWASP Top 10 (web) analogue |
|---|---|---|
| 1 | SQL Injection (dynamic SQL) | A03: Injection |
| 2 | Insufficient input validation | A03: Injection / A04: Insecure Design |
| 3 | Buffer/field overflows | (Memory safety — not a current web Top 10 category, closer to CWE Top 25) |
| 4 | Privilege escalation via batch/JCL | A01: Broken Access Control |
| 5 | Hardcoded credentials in JCL/config | A07: Identification & Authentication Failures |
| 6 | Weak/outdated access control (RACF etc.) | A01: Broken Access Control |
| 7 | Unencrypted legacy transport (FTP/TN3270) | A02: Cryptographic Failures |
| 8 | Weak cryptography / unencrypted comms / race conditions | A02: Cryptographic Failures |
| 9 | Poor error handling / info disclosure | A09: Security Logging & Monitoring Failures (related) |
| 10 | Integer overflow / unchecked arithmetic | (Closer to CWE-190, not a current web Top 10 category) |

---

*This is a synthesized, unofficial compilation for educational/awareness purposes — useful as a checklist when reviewing legacy COBOL code, but it should not be cited as an "official OWASP list," because no such list currently exists.*
