# A "Top 10" for COBOL Security Risks (Unofficial), Updated for 2026

## Important caveat first

There is no official OWASP Top 10 for COBOL. OWASP's own Top 10 project covers general web application risks, and OWASP maintains a handful of other official lists (API Security Top 10, Top 10 for LLM Applications, Mobile Top 10), but COBOL isn't one of them.

What exists instead is a scattering of vendor and community material: static analysis vendors, mainframe security blogs, training providers, each describing COBOL's most common security weaknesses, usually explicitly modeled on the OWASP Top 10 format. This document synthesizes that material into a single ranked list. Treat it as a community style compilation, not an OWASP endorsed standard. There's no consensus body ranking these the way there is for the real Top 10.

Sources drawn on include a COBOL specific security guide from static analysis vendor Kiuwan, mainframe risk write ups from Tripwire and 31Wedge, a mainframe security tutorial from MainframeMaster, a CISA listed NICCS training course on COBOL mainframe threats, Kiuwan's separate piece on COBOL/RPG memory safety issues, and current 2025/2026 reporting on mainframe modernization and AI assisted COBOL migration.

---

## 1. SQL Injection (dynamic SQL)

The best documented COBOL vulnerability class, and the one with the clearest historical vendor coverage. COBOL applications often use embedded SQL to talk to databases, and when those queries are built dynamically from external input, such as user submitted form data or batch input files, without sufficient sanitization, they become highly vulnerable to SQL injection. A program that concatenates an account number straight into a query string can be manipulated with input like `' OR '1'='1` to expose every record. See the companion `sql-injection-in-cobol.md` document for full examples.

## 2. Insufficient input validation generally

SQL injection is really a special case of a broader problem: COBOL programs frequently trust input without checking it. Every piece of data coming from outside a program (keyed input, files, parameters from other programs, or CICS commareas) should be validated before use, since invalid input can cause wrong results, injection attacks, or unstable behavior. Validation should include checking length, type, and range. This is covered in depth in the companion `safe-cobol-programming.md` document.

## 3. Buffer/field overflows from weak string handling

COBOL doesn't have the memory safety tooling of modern languages, and its string operations are correspondingly riskier. COBOL's string handling functions are limited compared to modern languages, increasing the risk of buffer overflows or unexpected behavior when handling input. Programs that don't validate input may accept overly long or malformed fields, leading to memory corruption, crashes, or unintended branching. This risk gets worse, not better, in more modern COBOL dialects: recent COBOL versions support dynamic ("heap") memory allocation and pointer arithmetic, which reopens the same class of buffer overflow issues found in C. Dynamic memory allocated via routines like CICS GETMAIN can be misused; for example, if a GETMAIN is never matched with a FREEMAIN, storage leaks that can expose sensitive information.

## 4. Privilege escalation via batch jobs, JCL, and scripts

Privilege escalation happens when a user gains higher access rights than intended, often through flaws in application logic, system misconfiguration, or leftover test routines in production COBOL applications. For instance, a poorly secured batch job might run under elevated privileges, letting a user inject unauthorized commands. This is distinct from a web app's usual privilege escalation story because the "commands" here are often JCL control statements or parameters, not HTTP requests.

## 5. Hardcoded / embedded credentials in JCL and config files

Older COBOL applications sometimes embed administrative credentials directly inside JCL scripts or configuration files, which can be exploited if those files are ever exposed. Systems lacking proper separation between development and production environments risk developers accessing sensitive operations unintentionally or maliciously.

## 6. Weak or outdated authentication / access control

Weak authentication and outdated access control methods expose COBOL systems to unauthorized access risk. Some mainframe shops still run systems where multiple users share a single superuser account, or where authentication relies solely on passwords, which increases the risk of credential compromise and untraceable activity. On IBM mainframes this usually plays out through the interaction between the COBOL program and the external security manager: on z/OS, RACF controls who can log on and which programs, datasets, and CICS transactions a user can run. The COBOL program itself doesn't bypass RACF, so if a user isn't authorized for a dataset, the OPEN simply fails, and developers are expected to request only the access their program actually needs (least privilege), adding their own authorization checks before sensitive operations where appropriate. A COBOL program that assumes RACF (or an equivalent like ACF2 or Top Secret) is correctly configured, without any of its own defense in depth checks, inherits every weakness of that external configuration, including stale, over permissioned profiles that were never cleaned up.

## 7. Insecure / unencrypted legacy transport protocols

Mainframe applications often still rely on decades old file transfer and terminal protocols. Legacy communication protocols like FTP and TN3270 transmit sensitive data, including credentials, without encryption, increasing vulnerability. If an exposed FTP service is compromised, an attacker can upload a malicious JCL program, which, given execute permission and sufficient privileges, can run arbitrary commands to infiltrate the mainframe server.

## 8. Weak or missing cryptography, unencrypted communications, and race conditions

A CISA listed training course targeted specifically at COBOL mainframe security frames the field's core risk categories as SQL injection, command injection, integer overflow, weak cryptography, unencrypted communications, and race conditions. The last three are frequently under discussed relative to injection flaws, but matter just as much in transaction processing systems handling financial or personal data.

## 9. Poor / overly verbose error handling (information disclosure)

Error handling in legacy COBOL code is often minimal or entirely absent, and when errors do occur they can dump detailed system messages to the screen or logs, exposing file paths, user roles, or stack traces. This is the mainframe analogue of a web app leaking stack traces to end users: it hands an attacker a map of internal structure for free.

## 10. Integer overflow / unchecked arithmetic

Called out explicitly alongside injection and cryptography issues in dedicated COBOL threat modeling material: integer overflow is one of the named common security issues affecting the confidentiality, integrity, and availability of COBOL programs on mainframes. Unlike a crash prone language, silent overflow in COBOL's fixed width numeric fields can quietly corrupt a financial calculation rather than obviously failing. See the `ON SIZE ERROR` discussion in the companion `safe-cobol-programming.md` document.

---

## What's changed since this list was first drafted

Recent COBOL security commentary (Kiuwan's continued guidance, Tripwire's 2025 update, and CISA's broader Secure by Design push) reinforces most of the risks above, but shifts the center of gravity. The recurring theme across 2025 and 2026 sources is that the greatest risks to COBOL systems today are environmental and architectural rather than purely language level. The COBOL code itself may be well written; the ecosystem around it is usually where things break down. The sections below fold in that shift.

### 11. Supply chain and dependency risk

Modern COBOL systems rarely run in isolation. They typically interact with Java middleware, MQ, CICS, Db2, IMS, REST gateways, SOAP services, FTP/SFTP servers, z/OS Connect, IBM MQ, and external authentication systems. The security of a COBOL application is therefore dependent on all of these surrounding components. A vulnerability in one of them can compromise an otherwise secure COBOL program, so secure configuration, timely patching, and dependency management belong in a COBOL security conversation rather than being treated as purely infrastructure concerns.

### 12. API exposure

REST APIs, JSON services, SOAP endpoints, and GraphQL gateways barely existed in the mainframe world twenty years ago. Today, tools like IBM z/OS Connect let COBOL programs running in CICS, IMS, or MVS batch act as either API providers or API requesters with comparatively little COBOL code, which has made exposing core COBOL logic as a service routine rather than exceptional. That convenience comes with a catch: the COBOL itself may be secure while the API layer in front of it is not. Common web API failure modes broken authentication, broken object level authorization, excessive data exposure, missing rate limiting, and weak input validation at the gateway now apply directly to systems whose backend is COBOL. Modern OWASP API Security guidance becomes directly relevant the moment a COBOL program is fronted by an API.

### 13. Insecure deserialization and data parsing

Modern Enterprise COBOL increasingly parses JSON, XML, CSV, and other web service payloads, formats it was never originally designed to handle. Poor validation of these payloads, especially structure and type checks before the data is mapped into COBOL data structures, is an emerging risk area that overlaps with both input validation (risk 2) and API exposure (risk 12).

### 14. Audit logging gaps

Mainframes are generally strong at system level logging, but applications built on top of them often aren't. Worthwhile additions to a COBOL security review include checking for insufficient audit trails, lack of tamper resistance in logs, missing failed authentication logging, and missing logging of privileged activity. This aligns with the logging and monitoring failures category in the mainstream OWASP Top 10.

### 15. Secrets management (an expansion of risk 5)

Hardcoded credentials in JCL are only part of the picture. Current expectations have moved toward externalized secrets vaults, tighter integration with RACF, ACF2, or Top Secret, hardware security modules, and ICSF based key management, rather than plaintext passwords sitting inside scripts or config files.

### 16. Secure configuration

Configuration mistakes, not just missing controls, are now responsible for a large share of mainframe compromises: overly permissive RACF profiles, excessive dataset access, unrestricted CICS transactions, weak TN3270 configuration, and anonymous FTP access all fall into this category. It's an infrastructure level risk, but one that directly determines how much damage a COBOL application level flaw can actually cause.

### 17. CI/CD pipeline security

Modern COBOL projects increasingly sit inside Git based workflows using Jenkins, GitHub Actions, Azure DevOps, or IBM Dependency Based Build. A compromised build pipeline can be as damaging as a compromised source repository, since pipeline access often includes the credentials and permissions needed to push directly to production artifacts. Recent industry writing on modernizing COBOL CI/CD pipelines highlights the importance of secure, containerized build systems for regulated environments.

### 18. Static application security testing (SAST)

Static analysis vendors are mentioned throughout this document, but it's worth stating the recommendation directly: organizations should integrate SAST into COBOL development pipelines. Modern analyzers can detect SQL injection, command injection, information leakage, unsafe pointer usage, and insecure file operations before deployment, catching many of the risks above earlier and more cheaply than a production incident would.

### 19. Secure by Design principles

Rather than relying solely on perimeter security, CISA's Secure by Design guidance, though not COBOL specific, applies well to legacy environments: least privilege, secure defaults, defense in depth, complete mediation, fail securely, secure logging, and input validation at trust boundaries. These are language independent principles, but they map cleanly onto everything discussed above and give a COBOL shop a framework for prioritizing the list.

### 20. New in 2026: AI assisted modernization as its own attack surface

A genuinely new risk category has emerged over the past several months. Mainframe modernization is increasingly being pitched around AI coding tools that can map dependencies, document workflows, and translate COBOL to languages like Java or Python far faster than manual analysis, a shift significant enough that it reportedly contributed to a sharp single day drop in a major mainframe vendor's stock in early 2026 when a competitor argued modernization could now happen "in quarters instead of years." Whatever the merits of that claim, security researchers have pointed out a real second order risk: once AI tooling sits inside the modernization pipeline (build scripts, dependency updates, wrappers, logging stacks, service frameworks) it becomes privileged automation that can potentially be influenced by untrusted input somewhere in that chain. The useful threat model isn't "the model might translate the code wrong." It's that compromise doesn't need to happen in the COBOL source itself to land in the production artifacts that come out the other end of an AI assisted migration. A related, more mundane point raised in the same wave of commentary: COBOL applications frequently store sensitive data in cleartext inside mainframe databases, and that has historically been tolerable because z/OS perimeter controls kept the data contained. Once modernization starts moving that same data to cloud platforms, APIs, and SaaS tools, the old assumption stops holding and the cleartext storage becomes a much bigger problem than it used to be.

---

## A dissenting view worth knowing about

Not everyone in the mainframe world agrees these risks map cleanly onto "modern" vulnerability classes. On an older mainframe systems forum, one practitioner pushed back on applying web style threat models to COBOL/CICS wholesale, arguing in substance that standard COBOL and CICS aren't a stack based architecture, so classic workstation style issues like buffer overruns, code injection, and cross site scripting are unlikely to show up the same way in that code.

This view is worth flagging for balance, but it's largely outdated relative to the more recent sources above. It predates the shift toward web and mobile front ends sitting in front of mainframe transactions, dynamic SQL becoming common, newer COBOL dialects adding pointer arithmetic and heap allocation, and now COBOL systems being wired directly into REST APIs and AI assisted modernization pipelines, all of which reintroduce exactly the classes of risk that view dismisses.

## A rough re ranking for 2025/2026

Weighting the list by how real world COBOL adjacent compromises actually seem to happen today, rather than by how cleanly each risk maps to a classic vulnerability class, produces a somewhat different order than the original Top 10 above:

| Rank | Risk |
|---|---|
| 1 | Injection (SQL, command, and now API level) |
| 2 | Broken authentication and authorization |
| 3 | Input validation (including deserialization of JSON/XML/CSV) |
| 4 | Legacy protocols and weak/missing encryption |
| 5 | Secrets management |
| 6 | Configuration errors |
| 7 | Information leakage / logging gaps |
| 8 | Buffer/pointer misuse |
| 9 | Integer overflow |
| 10 | Supply chain, CI/CD, and AI tooling in the modernization pipeline |

This reordering reflects that attackers more often exploit weak identity, misconfiguration, exposed APIs, and surrounding infrastructure than classic memory corruption in the COBOL code itself. Treat this table as a discussion prompt rather than a settled ranking. As with the original list, there's no governing body that has actually voted on this.

## Summary table

| # | Risk | Nearest OWASP Top 10 (web) analogue |
|---|---|---|
| 1 | SQL Injection (dynamic SQL) | A03: Injection |
| 2 | Insufficient input validation | A03: Injection / A04: Insecure Design |
| 3 | Buffer/field overflows | Memory safety, closer to CWE Top 25 than the current web Top 10 |
| 4 | Privilege escalation via batch/JCL | A01: Broken Access Control |
| 5 | Hardcoded credentials in JCL/config | A07: Identification & Authentication Failures |
| 6 | Weak/outdated access control (RACF etc.) | A01: Broken Access Control |
| 7 | Unencrypted legacy transport (FTP/TN3270) | A02: Cryptographic Failures |
| 8 | Weak cryptography / unencrypted comms / race conditions | A02: Cryptographic Failures |
| 9 | Poor error handling / info disclosure | A09: Security Logging & Monitoring Failures (related) |
| 10 | Integer overflow / unchecked arithmetic | Closer to CWE 190 than the current web Top 10 |
| 11 | Supply chain and dependency risk | A06: Vulnerable and Outdated Components |
| 12 | API exposure | OWASP API Security Top 10 |
| 13 | Insecure deserialization / data parsing | A08: Software and Data Integrity Failures |
| 14 | Audit logging gaps | A09: Security Logging & Monitoring Failures |
| 15 | Secrets management | A07: Identification & Authentication Failures |
| 16 | Secure configuration | A05: Security Misconfiguration |
| 17 | CI/CD pipeline security | A08: Software and Data Integrity Failures |
| 18 | SAST adoption | Cross cutting, not a single OWASP category |
| 19 | Secure by Design principles | Cross cutting, not a single OWASP category |
| 20 | AI assisted modernization risk | Emerging, no direct OWASP web analogue yet |

---

*This is a synthesized, unofficial compilation for educational and awareness purposes. It's useful as a checklist when reviewing legacy COBOL code or planning a modernization project, but it should not be cited as an "official OWASP list," because no such list currently exists.*
