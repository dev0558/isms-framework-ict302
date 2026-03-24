# Password Standard: Change Documentation

**Document:** Password Standard
**Prior Version:** v2
**Updated Version:** v3
**Author:** Bhargav Raj Dutta
**Date:** November 2025
**Total Changes:** 18

---

## Change Log

| # | Change Description | Section Affected |
|---|---|---|
| 1 | Added new definitions (PII, MFA, Passphrase, IAM) to establish consistent terminology | Definitions |
| 2 | Added entirely new sections: Multi-Factor Authentication, Monitoring and Alerts, Password Screening and Validation, Rate Limiting and Account Lockout | Sections 3 through 6 |
| 3 | Increased minimum password length for standard user accounts (aligned with NIST SP 800-63B §5.1.1.1) | Standard User Table |
| 4 | Added passphrase-based authentication as recommended approach for standard users | Standard User Table |
| 5 | Changed password duration from time-based expiry to event-driven change only on compromise | Standard User Table |
| 6 | Increased minimum password length for Cloud Identity Provider administrator accounts | Cloud Admin Table |
| 7 | Added passphrase-based authentication requirement for cloud administrators | Cloud Admin Table |
| 8 | Replaced time-based MFA duration with no-expiration event-driven model for cloud admin | Cloud Admin Table |
| 9 | Increased minimum password length for directory service administrator accounts | Directory Admin Table |
| 10 | Added randomly generated credential requirement for system and service accounts | Service Account Table |
| 11 | Removed 365-day password rotation for service accounts. Replaced with event-driven change | Service Account Table |
| 12 | Increased minimum password length for generic and shared accounts | Generic Accounts Table |
| 13 | Increased minimum password length for application accounts (Finance) | Application Account Table |
| 14 | Removed 90-day password rotation for application accounts. Replaced with event-driven change | Application Account Table |
| 15 | Increased minimum password length for application accounts (HR) | Application Account Table |
| 16 | Added privileged account controls section requiring unique credentials and annual review | Section 2: Privileged Controls |
| 17 | Added approved password management systems with version and permitted password type requirements | Password Management Table |
| 18 | Added MFA redundancy requirement: minimum 2 registered methods per user | Section 3.4: MFA |

## Key Technical Decisions

**Elimination of time-based rotation:** Every account type in the prior standard had a scheduled rotation period (90 days for application accounts, 365 days for service accounts, "unlimited with MFA" for admin accounts). I removed all of these and replaced them with event-driven triggers. This is the single most impactful change, directly aligned with NIST SP 800-63B Section 5.1.1.2.

**Length over complexity:** The prior standard relied on complexity composition rules (uppercase, lowercase, number, symbol). I shifted the approach toward length-based entropy, introducing passphrase authentication and raising minimums significantly. This reflects NIST's finding that long passphrases provide better security than short complex passwords.

**Four new sections:** Sections 3 through 6 did not exist in the prior version. I authored these entirely: MFA requirements, monitoring and alerting, breached password screening, and rate limiting with lockout controls.
