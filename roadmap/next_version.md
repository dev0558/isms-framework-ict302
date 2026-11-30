# Roadmap: Next Version

Every gap that the analyses found but the submitted documents did not close. They are ordered by risk reduction per unit of effort.

## Priority 1: Authentication (Password Standard and Policy)

| # | Change | Source | Why it's first |
|---|---|---|---|
| 1 | Remove all scheduled rotation (90-day application, 365-day privileged, service and generic); change only on events | SP 800-63B 5.1.1.2 | Rotation makes passwords weaker and generates help-desk load |
| 2 | Add a **breached-password screening** section: blocklist, breach corpus and dictionary check at creation and change | SP 800-63B 5.1.1.2 | This is what replaces rotation as the safeguard |
| 3 | Azure AD admin: min 8 / max 12 → min 15 / max 127 | SP 800-63B 5.1.1.1–2 | The highest-privilege account has the weakest rule |
| 4 | Drop "all 4 character classes" composition rules; lean on length and passphrases | SP 800-63B 5.1.1.2 | Composition rules add friction without adding entropy |
| 5 | Add throttling and CAPTCHA before lockout | SP 800-63B 5.2.2 | Lockouts alone can be abused to deny service |
| 6 | Require at least 2 registered MFA methods (carry over from the CoU v10 draft) | ASD E8 MFA | Recovery without falling back to SMS or the help desk |
| 7 | Policy §3.3.2: "changed periodically" → "changed on compromise or role change" | Consistency with #1 | |
| 8 | Add an IAM principle and a named log owner | CSF PR.AA-01, PR.PS-04 | |
| 9 | Six-monthly review cycle for the Standard | CSF GV.PO-02 | |

## Priority 2: Infrastructure

| # | Change | Source |
|---|---|---|
| 10 | Encryption: full-disk at rest, TLS 1.2+ in transit | CSF PR.DS-02, ISO A.8.24 |
| 11 | Hardware and software asset inventory with named owners | CSF ID.AM-01, ID.AM-02, ISO A.5.9 |
| 12 | Restore a measurable availability target (e.g. 99.9%) | ISO A.8.14 |
| 13 | Review cycle | CSF GV.PO-02 |
| 14 | Address unsolicited personal information in disposal and storage | APP 4 |

## Priority 3: Conditions of Use

| # | Change | Source |
|---|---|---|
| 15 | Finalise the v10 draft (BYOD baseline, 2 MFA methods, log minimum, social engineering) | Change log |
| 16 | Incident-reporting timeframe (e.g. within 24 hours) | SOCI Act |
| 17 | Application allow-listing and Office macro controls, or a reference to the ICT Security Standard | ASD E8 |
| 18 | Accountability per stakeholder group, plus a review cycle | CSF GV.SC-02, GV.PO-02 |

**Result if all of this lands:** every NIST SP 800-63B control would be implemented, and every CSF 2.0 gap found in these four documents would be closed.
