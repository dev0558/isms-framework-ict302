# Enterprise ISMS Security Framework (ICT302)

**Final Year Capstone Project | Murdoch University Dubai | 2025**
**Degree:** Bachelor of Information Technology (Cybersecurity and Digital Forensics)

This repository documents my contributions to an enterprise Information Security Management System (ISMS) review and modernization project completed as part of ICT302 at Murdoch University Dubai. The project involved auditing, gap-analyzing, and updating existing governance documents to align with current industry frameworks.

This repository contains my original analytical work including change documentation, gap analysis, compliance mapping methodology, and framework alignment. Full policy documents are not included as they remain institutional property.

---

## Project Scope

Our team was assigned a set of existing ISMS governance documents within a simulated enterprise university environment. My responsibility was to review, identify gaps, and produce updated versions of the following documents:

| Document | Type | My Version | Changes Tracked |
|---|---|---|---|
| Password Policy | Policy | v4 (from v3) | 18 changes |
| Password Standard | Standard | v3 (from v2) | 18 changes |
| IT Infrastructure Policy | Policy | v2 (from v1) | 18 changes |
| IT Conditions of Use | Policy | v9 (from v8) | 16 changes |
| Gap Analysis: Password Standard | Analysis | v1 (new) | Original work |

Total: 5 documents, 70 individually tracked and documented changes, 1 original gap analysis.

## Frameworks Applied

Every change was mapped to at least one of the following frameworks:

| Framework | Application |
|---|---|
| ISO/IEC 27001:2022 | Annex A control alignment across all documents |
| NIST Cybersecurity Framework 2.0 | Function-level mapping (Govern, Identify, Protect, Detect, Respond, Recover) |
| NIST SP 800-63B | Password and authentication control modernization |
| Australian Privacy Principles (APPs) | Data handling and PII protection |
| Security of Critical Infrastructure Act 2018 | Resilience and incident reporting obligations |
| ASD Essential Eight | Authentication maturity alignment |

## What I Did

### Password Policy and Standard Modernization

The most significant technical contribution was rewriting the password policy and standard to align with NIST SP 800-63B. The prior versions used outdated practices that NIST research has shown to weaken security. Key changes I introduced:

**Removed forced periodic password rotation** across all account types. The prior standard enforced 90-day to 365-day rotation schedules depending on account type. I replaced all scheduled expiry with event-driven resets triggered only by compromise indicators, staff departure, or security incidents. This directly aligns with NIST SP 800-63B Section 5.1.1.2.

**Increased minimum password lengths** across all account types. I raised minimums from 8 characters to between 12 and 35 characters depending on account classification, prioritizing length-based entropy over complexity rules.

**Introduced passphrase-based authentication** as the recommended approach for standard and privileged accounts, supported by increasing the maximum accepted length to 127 characters.

**Added breached password screening** as a mandatory control. New sections require all passwords to be checked against known compromised databases (Have I Been Pwned, NIST banned password list, common dictionaries) at creation, change, and periodically.

**Made MFA mandatory** across all account types with no exceptions for privileged accounts. Added requirements for users to register at least two MFA methods for redundancy.

**Introduced rate limiting and progressive lockout** with per-account-type thresholds, CAPTCHA challenges, and automated alerting on lockout events.

### IT Infrastructure Policy Updates

I restructured and expanded the IT Infrastructure Policy to address modern security requirements that were missing from the prior version. Key additions:

**Network segmentation** requirements with deny-by-default firewall policy between network segments.

**Encryption requirements** including full disk encryption for all endpoints and TLS 1.2+ for all data in transit.

**Continuous vulnerability scanning** with risk-based remediation tracking.

**Log retention and integrity** requirements (6-12 months depending on data classification) with centralized logging and tamper detection.

**Asset lifecycle management** including security assessment before procurement, unique asset identifiers, and secure decommissioning through cryptographic erasure.

**Business continuity and disaster recovery** requirements for critical infrastructure.

### IT Conditions of Use Updates

I modernized the acceptable use policy with significant additions:

**Artificial Intelligence policy sections.** Added both acceptable and unacceptable use of AI, covering data upload restrictions, academic integrity, unauthorized model training, and approved use cases. This was a completely new addition reflecting current technology concerns.

**Updated malware definitions** to include current threat types (ransomware, spyware, keyloggers).

**Added cloud storage governance** restricting university data to approved platforms only.

**Added data exfiltration** and cryptocurrency mining prohibitions.

**Mandatory MFA** with two-method registration requirement.

### Language and Enforceability

Across all documents I converted passive voice to active voice, replaced "should" with "must" for mandatory controls, added standardized definitions sections, and established consistent terminology.

## Gap Analysis: NIST SP 800-63B

I conducted a control-by-control gap analysis of the Password Standard against NIST SP 800-63B requirements. This was original analytical work.

| NIST Section | Control | Gap Found | Remediation Applied |
|---|---|---|---|
| 5.1.1.1 | Minimum Password Length | Yes | Increased minimums across all account types |
| 5.1.1.2 | Maximum Length >= 64 | Yes | Defined 127-character maximum acceptance |
| 5.1.1.2 | Breach Screening | Yes | Added mandatory screening against multiple databases |
| 5.1.1.2 | No Periodic Expiry | Yes | Removed all scheduled rotation |
| 5.1.1.2 | Event-Driven Reset | Yes | Added compromise-triggered reset procedures |
| 5.1.1.2 | Spaces and Full ASCII | No | Already supported |
| 5.2.1 | MFA for Privileged | Yes | Made MFA mandatory with no exceptions |
| 5.2.2 | Rate Limiting | Yes | Added progressive lockout and CAPTCHA |

Result: 7 gaps identified out of 8 controls assessed. All 7 remediated in the updated standard (100% closure).

## Change Documentation

Detailed change logs for each document are in the `/changes` directory. Each entry records the change number, what was changed, which section was affected, and the rationale. These change logs represent my direct contributions to each document.

## Compliance Mapping Approach

The `/compliance-mapping` directory contains my methodology for mapping controls across frameworks. This demonstrates the traceability approach used, not the institutional controls themselves.

## Repository Structure

```
isms-framework-ict302/
|
|__ README.md
|
|__ changes/
|   |__ password_policy_changes.md
|   |__ password_standard_changes.md
|   |__ infrastructure_policy_changes.md
|   |__ conditions_of_use_changes.md
|
|__ gap-analysis/
|   |__ nist_800_63b_password_gap_analysis.md
|
|__ methodology/
|   |__ framework_overview.md
|   |__ review_methodology.md
|
|__ compliance-mapping/
    |__ mapping_approach.md
```

## Skills Demonstrated

This project required working knowledge of:

Security governance and GRC (Governance, Risk, and Compliance), ISO/IEC 27001:2022 Annex A control structure, NIST Cybersecurity Framework 2.0 function mapping, NIST SP 800-63B authentication guidelines, Australian Privacy Principles and Privacy Act 1988, SOCI Act 2018 critical infrastructure obligations, ASD Essential Eight maturity model, policy writing and document governance, gap analysis and compliance traceability, and risk-based prioritization of security controls.

## Author

**Bhargav Raj Dutta**
Bachelor of Information Technology (Cybersecurity and Digital Forensics)
Murdoch University Dubai, Class of 2025

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/bhargavrajdutta)
[![GitHub](https://img.shields.io/badge/GitHub-dev0558-black)](https://github.com/dev0558)
