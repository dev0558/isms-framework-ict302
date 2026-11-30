# Password Policy (3050): v3 → v4

| | |
|---|---|
| **Prior version** | 3050_3 |
| **Updated version** | 3050_4 (submitted as "3050_3 Updated") |
| **Author** | Bhargav Raj Dutta |
| **Date** | October 2025 |
| **Tracked changes** | 14 |

The policy states the principles. The [Password Standard](password_standard_changes.md) holds the numbers. A large part of this revision moved procedural detail out of the policy so the two documents stop overlapping. That direction came from a line-by-line review of all 29 clauses, each mapped to NIST CSF 2.0, ISO 27001 and the ASD Essential Eight.

## Change log

| # | Section | Before (v3) | After (v4) | Why |
|---|---|---|---|---|
| 1 | Purpose | "Promote user awareness of good password practices" | Awareness delivered through cyber-hygiene workshops | Makes the objective actionable (ISO A.6.3) |
| 2 | §1.3 | New or changed passwords changed "if the system permits" | Temporary passwords must be changed immediately | Clearer trigger |
| 3 | §1.4 | Reset via one-time code | Reset via one-time password, code or authenticator | Covers modern reset methods |
| 4 | §1.5 | Use "Report Message", then delete | Treat as phishing and inform the IT team | Routes reports to people who can act (ISO A.6.8) |
| 5 | §2.2 | Passwords "should" be actively defended | Passwords **must** be actively defended | Enforceable language |
| 6 | §2.2.1 | "Software tool utilising encryption" | Memorised or stored in an encrypted password manager | Plain-language control |
| 7 | §2.2.4 | Change when breach known or suspected; University "may" reset | Change on compromise **or any indicator of compromise (IoC)**; IT **must** act immediately (reset or suspend) | Event-driven change (SP 800-63B 5.1.1.2) |
| 8 | §3.1 | Admin passwords "may only" be stored in an approved manager | **Must** be stored in an approved manager | Enforceable language |
| 9 | §3.3.3 | (none) | Annual review of every administrator account | ASD E8 Restrict admin privileges, ISO A.5.18 |
| 10 | §5.5 | (none) | Password manager mandatory for all privileged accounts | ISO A.5.17 |
| 11 | §5.1 (old 5.2) | Passwords in scripts "should" be stored encrypted; clear memory after use | **Must** be stored encrypted in a separate file and directory | Keeps the outcome, drops implementation detail |
| 12 | Old §5.1 | UI must not say which credential is wrong | Removed from the policy | Implementation detail; flagged to carry into the Standard |
| 13 | Old §5.6 and 5.7 | Lockout logging, alerting and investigation | Moved to Password Standard §4 Monitoring and Alerts | Procedure belongs in the standard |
| 14 | Whole document | Mixed Australian and US spelling | Spelling standardised (e.g. "authorised" → "authorized") | Consistency |

## Client review (November 2025)

The client's ITS reviewer praised three things in this version: the **cyber-hygiene awareness** emphasis (#1), the **stronger instructions on temporary passwords** (#2), and the **clearer password-manager references** (#6, #10).

They also asked for more work:
- Fix grammar, structure and duplicated NavexOne links.
- Back prescriptive statements with an authoritative control reference.
- Make terminology consistent ("Murdoch users", "Authorised users", "user").
- Replace the legacy admin-rotation wording.
- Align with NIST SP 800-63B:
  - no periodic expiry
  - passphrases over composition rules
  - breached-password screening
  - MFA as the policy-level default
  - resets tied to an identity-proofing standard
- Keep every configuration parameter in the Standard.

Each of these is now an item on the [roadmap](../roadmap/next_version.md).

## Still open

§3.3.2 still says admin and system passwords "must be changed periodically". That should become event-driven once the Standard drops scheduled rotation (see the [roadmap](../roadmap/next_version.md)). The team's NIST CSF 2.0 analysis also flagged two policy gaps: no IAM principle (PR.AA-01) and no defined owner for authentication logs (PR.PS-04).
