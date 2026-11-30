# Roadmap: Next Version

Every gap that the analyses or the client review found and the submitted documents did not close. The list is ordered by risk reduction per unit of effort.

**Sources:**
- **800-63B:** my gap analysis
- **CSF:** NIST CSF 2.0 findings
- **AU:** the Australian compliance map
- **Client:** the November 2025 review of the Password Policy by the client's ITS reviewer. It asked for the same NIST direction this gap analysis arrived at.

## Priority 1: Authentication (Password Standard and Policy)

| # | Change | Source | Why it's first |
|---|---|---|---|
| 1 | Remove all scheduled rotation (90-day application, 365-day privileged, service and generic); change only on events | 800-63B 5.1.1.2 · Client | Rotation makes passwords weaker and generates help-desk load |
| 2 | Add a **breached-password screening** section: blocklist, breach corpus and dictionary check at creation and change | 800-63B 5.1.1.2 · Client ("a hard requirement") | This is what replaces rotation as the safeguard |
| 3 | Azure AD admin: min 8 / max 12 → min 15 / max 127 | 800-63B 5.1.1.1–2 | The highest-privilege account has the weakest rule |
| 4 | Drop "all 4 character classes" composition rules; lean on length and passphrases | 800-63B 5.1.1.2 · Client | Composition rules add friction without adding entropy |
| 5 | State **MFA as the default requirement in the policy itself**, not only "as directed by the Standard" | Client | The current wording is too soft |
| 6 | Password reset must reference an **identity-proofing standard** (NIST SP 800-63A) | Client | Audit defensibility |
| 7 | Policy §3.3.2: "changed periodically" → "changed on compromise or role change" | Client (legacy rotation language) · consistency with #1 | |
| 8 | Move every remaining configuration parameter (length, lockout, rotation, exceptions, breach triggers) into the Standard | Client (structure) | The policy sets principles; the Standard sets specifics |
| 9 | Add throttling and CAPTCHA before lockout | 800-63B 5.2.2 | Lockouts alone can be abused to deny service |
| 10 | Require at least 2 registered MFA methods (carry over from the CoU v10 draft) | AU · E8 MFA | Recovery without falling back to SMS or the help desk |
| 11 | Add an IAM principle and a named log owner | CSF PR.AA-01, PR.PS-04 | |
| 12 | Editorial pass: one term for users, fix grammar and structure, remove duplicated NavexOne links, cite an authoritative control for each prescriptive statement | Client | Legal defensibility and readability for non-technical readers |
| 13 | Six-monthly review cycle for the Standard | CSF GV.PO-02 | |

## Priority 2: Infrastructure

| # | Change | Source |
|---|---|---|
| 14 | Encryption: full-disk at rest, TLS 1.2+ in transit | CSF PR.DS-02, ISO A.8.24 |
| 15 | Hardware and software asset inventory with named owners | CSF ID.AM-01, ID.AM-02, ISO A.5.9 |
| 16 | Restore a measurable availability target (e.g. 99.9%) | ISO A.8.14 |
| 17 | Review cycle | CSF GV.PO-02 |
| 18 | Address unsolicited personal information in disposal and storage | APP 4 |

## Priority 3: Conditions of Use

| # | Change | Source |
|---|---|---|
| 19 | Finalise the v10 draft (BYOD baseline, 2 MFA methods, log minimum, social engineering) | Change log |
| 20 | Incident-reporting timeframe (e.g. within 24 hours) | SOCI Act |
| 21 | Application allow-listing and Office macro controls, or a reference to the ICT Security Standard | ASD E8 |
| 22 | Accountability per stakeholder group, plus a review cycle | CSF GV.SC-02, GV.PO-02 |

**Result if all of this lands:**
- every NIST SP 800-63B control is implemented
- every CSF 2.0 gap found in these four documents is closed
- every point in the client review is answered
