# IT Infrastructure Policy: Change Documentation

**Document:** IT Infrastructure Policy
**Prior Version:** v1
**Updated Version:** v2
**Author:** Bhargav Raj Dutta
**Date:** November 2025
**Total Changes:** 18

---

## Change Log

| # | Change Description | Section Affected |
|---|---|---|
| 1 | Restructured physical security requirements from generic to specific data centre and network room controls | Sections 1.1 and 1.2 |
| 2 | Consolidated and clarified user responsibility for equipment removal and relocation | Section 1.3 |
| 3 | Added continuous vulnerability scanning and risk-based remediation tracking requirement | Section 1.7 |
| 4 | Added hardware asset inventory requirements including owner details and OS level tracking | Section 1.8 |
| 5 | Added software asset management and application control requirements | Section 1.9 |
| 6 | Added encryption requirements for data at rest (full disk encryption) and data in transit (TLS 1.2+) | Section 1.10 |
| 7 | Added secure remote access requirement including VPN and mandatory MFA for all remote users | Section 2.2 |
| 8 | Added continuous monitoring for infrastructure with automated alerting on service interruptions | Section 2.3 |
| 9 | Added detailed log retention requirements (6 to 12 months) with integrity monitoring and tamper detection | Section 2.4 |
| 10 | Added incident response integration: security alerts must trigger IR procedures and be tracked to resolution | Section 2.5 |
| 11 | Added mandatory security assessment requirement for all IT procurement before acquisition | Section 3.1 |
| 12 | Added unique asset identifier and ownership record requirement for all new infrastructure | Section 3.2 |
| 13 | Simplified asset movement requirements and added logging obligation for all transfers | Sections 3.3 and 3.4 |
| 14 | Added privileged device security requirement mandating MFA and full disk encryption | Section 3.5 |
| 15 | Added annual asset lifecycle review with end-of-life identification and replacement scheduling | Section 3.6 |
| 16 | Added network segmentation requirement with deny-by-default firewall policy between segments | Section 1.6 |
| 17 | Added business continuity and disaster recovery plan requirements for critical infrastructure | Section 2.7 |
| 18 | Added change management requirement for communications infrastructure modifications | Section 4.1 |

## Rationale

The prior version was a brief document focused mainly on equipment lifecycle tables. It lacked security-specific controls for encryption, segmentation, monitoring, logging, and incident response integration. All 18 changes bring the policy into alignment with ISO 27001:2022 Annex A technological controls and NIST CSF 2.0 Protect and Detect functions.
