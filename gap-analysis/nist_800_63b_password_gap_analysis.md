# Gap Analysis: Password Standard vs NIST SP 800-63B

**Framework:** NIST SP 800-63B Digital Identity Guidelines
**Document Assessed:** Password Standard (prior version v2)
**Assessment Date:** November 2025
**Assessor:** Bhargav Raj Dutta

---

## Methodology

The prior version of the Password Standard was evaluated control-by-control against the authentication requirements in NIST SP 800-63B. Each requirement was checked for presence, adequacy, and alignment. Gaps were classified and remediated in the updated version.

## Results

| NIST Section | Control | Gap? | Gap Description | How I Remediated It |
|---|---|---|---|---|
| 5.1.1.1 | Minimum Password Length | Yes | Minimum lengths were well below NIST recommendations. Some account types only required 8 characters | Raised minimums across all account types, prioritizing length-based entropy over complexity |
| 5.1.1.2 | Maximum Length >= 64 | Yes | Maximum length was not explicitly defined | Defined maximum acceptance length across all account types to support passphrases |
| 5.1.1.2 | Breach Screening | Yes | No mechanism existed to check passwords against known compromised databases | Added a new section mandating screening against HIBP, NIST banned list, and common dictionaries at creation, change, and periodically |
| 5.1.1.2 | No Periodic Expiry | Yes | Time-based expiry enforced across multiple account types (90-day and 365-day rotation). This leads to predictable password mutations | Removed all scheduled expiry. Replaced with event-driven resets triggered by compromise, departure, or incident |
| 5.1.1.2 | Event-Driven Reset | Yes | No documented procedure for what to do when credentials are compromised | Added explicit event-driven reset triggers per account type with defined timelines |
| 5.1.1.2 | Spaces and Full ASCII | No | Already supported. No gap identified | N/A |
| 5.2.1 | MFA for Privileged | Yes | Privileged accounts could operate without MFA. No mandatory enforcement existed | Made MFA mandatory for all account types. No exceptions for privileged accounts. Added redundancy requirement (2 registered methods) |
| 5.2.2 | Rate Limiting and Brute-Force Protection | Yes | No rate limiting or progressive lockout existed. Systems were vulnerable to brute-force attacks | Added new section with progressive lockout thresholds per account type, CAPTCHA challenges, and automated alerting |

## Summary

| Metric | Value |
|---|---|
| Total NIST controls assessed | 8 |
| Gaps identified | 7 |
| No gap | 1 |
| Gaps remediated in updated version | 7 out of 7 |
| Closure rate | 100% |

## Key Takeaways

The most impactful finding was the continued use of time-based password rotation across all account types. This is explicitly discouraged by NIST SP 800-63B and has been shown to produce weaker security outcomes. Removing it and replacing with event-driven resets was the single highest-value change in the project.

The second most significant gap was the complete absence of breached credential screening. Given the availability of free APIs (Have I Been Pwned) and NIST's own published banned password lists, this was a straightforward gap to close with significant security benefit.
