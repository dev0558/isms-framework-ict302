# Password Standard (3051): v2 → v3

| | |
|---|---|
| **Prior version** | 3051_2 |
| **Updated version** | 3051_3 |
| **Author** | Bhargav Raj Dutta |
| **Date** | October 2025 |
| **Tracked changes** | 19 |

![Before and after chart](../assets/password-standard-before-after.svg)

## Change log

Every row was verified against the submitted v3 document. Values in the "Before" column are quoted from v2.

### Password construction tables

| # | Account type | Before (v2) | After (v3) | Framework link |
|---|---|---|---|---|
| 1 | Standard user | Min length 8 | Min length 12 | SP 800-63B 5.1.1.1, ISO A.5.17 |
| 2 | Standard user | 3 of 4 character classes | All 4 character classes | ISO A.5.17 |
| 3 | Standard user | MFA "unless exempted" | MFA via Microsoft Authenticator, unless exempted | ASD E8 MFA, ISO A.8.5 |
| 4 | Past users | Password duration unlimited | 6 months | ISO A.5.18 (access rights) |
| 5 | Standard user (AD) | 10 bad attempts in 30 min → 30 min lockout | → 1 hour lockout | SP 800-63B 5.2.2 |
| 6 | Standard user (Azure AD) | More than 8 bad attempts → 35 min | More than 10 bad attempts → 60 min | SP 800-63B 5.2.2 |
| 7 | Azure AD admin | Lockout only | Lockout plus account flagged to IT | CSF 2.0 DE.CM |
| 8 | AD admin accounts | 3 of 4 character classes | All 4 character classes | ISO A.5.17 |
| 9 | AD admin accounts | MFA "unless exempted" | MFA **without any exemption** | SP 800-63B 5.2.1, ASD E8 MFA |
| 10 | AD admin accounts | 5 bad attempts in 15 min → 30 min | 10 bad attempts in 10 min → 60 min | SP 800-63B 5.2.2 |
| 11 | AD admin accounts | 365 days | 365 days or 6 months, with a departing-staff rationale | ISO A.5.18 |
| 12 | System / service accounts | 3 of 4 classes, 30 min lockout, no MFA clause | All 4 classes, 50 min lockout, flagged to IT, "MFA is necessary" | ISO A.8.2, A.8.5 |
| 13 | Privileged admin passwords | Min 12, 3 of 4 classes, 30 min lockout | **Min 15**, all 4 classes, 40 min lockout | SP 800-63B 5.1.1.1 |
| 14 | Generic accounts | 30 min lockout | 60 min lockout | SP 800-63B 5.2.2 |
| 15 | Application: Finance1 | Min length 8 | Min length 12 | SP 800-63B 5.1.1.1 |
| 16 | Application: HR Core | Min length 8 | Min length 12 | SP 800-63B 5.1.1.1 |

### New sections (did not exist in v2)

| # | Section | What it requires | Framework link |
|---|---|---|---|
| 17 | §2 Privileged Account Controls | Unique credentials per system. Shared admin passwords are prohibited unless stored in the password manager. Yearly review of privileged accounts by IT Security. | ISO A.5.18, A.8.2, ASD E8 Restrict admin privileges |
| 18 | §3 Multi-Factor Authentication | MFA on every login to university systems, using Microsoft Authenticator. MFA tokens must be protected. | ISO A.8.5, CSF 2.0 PR.AA-03, ASD E8 MFA |
| 19 | §4 Monitoring and Alerts | Lockouts raise automated alerts to IT Security. Failed-login patterns are reviewed weekly. Passwords are never logged and are treated as PII. | ISO A.8.15, A.8.16, CSF 2.0 DE.CM |

## Design notes

**Length went up, lockouts got longer, and admin MFA lost its exemption.** These were the changes that could be made within the existing table format and the term timeline.

**What v3 did not do (yet).** The [NIST SP 800-63B gap analysis](../gap-analysis/nist_800_63b_password_gap_analysis.md) found gaps that v3 only partly closes:

- Scheduled rotation (90 days for application accounts, 365 days for privileged, service and generic accounts) is still there.
- No breached-password screening section exists.
- The Azure AD admin row is unchanged at min 8 / max 12.
- v3 *tightened* composition rules, which NIST SP 800-63B advises against.

All four are the first items on the [v-next roadmap](../roadmap/next_version.md).
