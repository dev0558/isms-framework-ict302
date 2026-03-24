# Framework Overview

**Project:** ICT302 Enterprise ISMS Framework
**Institution:** Murdoch University Dubai
**Author:** Bhargav Raj Dutta
**Degree:** Bachelor of Information Technology (Cybersecurity and Digital Forensics)
**Year:** 2025

---

## Project Context

ICT302 is the final-year capstone unit in the Cybersecurity and Digital Forensics program at Murdoch University Dubai. The project simulates an enterprise ISMS review engagement where students are assigned existing governance documents and tasked with auditing, gap-analyzing, and producing updated versions aligned to current industry frameworks.

The project exposes students to the Governance, Risk, and Compliance (GRC) side of cybersecurity, which represents a significant portion of the industry outside of penetration testing and red team operations.

## My Role

I was responsible for reviewing and updating 5 governance documents:

1. Password Policy (policy-level authentication governance)
2. Password Standard (technical implementation requirements per account type)
3. IT Infrastructure Policy (infrastructure security, availability, and lifecycle)
4. IT Conditions of Use (acceptable and unacceptable use of IT systems)
5. Gap Analysis for the Password Standard (original analytical work against NIST SP 800-63B)

For each document, I identified gaps against the target frameworks, authored specific remediations, tracked every change in formal change history tables, and ensured the updated version used enforceable language.

## Frameworks Used

### ISO/IEC 27001:2022
The primary governance framework. I mapped changes across Annex A domains: organizational controls (A.5), people controls (A.6), physical controls (A.7), and technological controls (A.8). Key controls addressed include A.5.17 (Authentication Information), A.8.5 (Secure Authentication), A.8.20 (Network Security), A.5.10 (Acceptable Use), and A.5.29 (ICT Continuity).

### NIST Cybersecurity Framework 2.0
Controls were mapped to the six CSF functions: Govern, Identify, Protect, Detect, Respond, and Recover. The majority of my changes fell under Protect (PR.AC, PR.DS, PR.IP, PR.PT) and Detect (DE.CM) functions.

### NIST SP 800-63B Digital Identity Guidelines
The primary framework for the password modernization work. I conducted a section-level gap analysis against this standard, which drove the elimination of forced rotation, introduction of passphrase authentication, breached credential screening, and MFA mandates.

### Australian Privacy Principles (APPs)
As the institution operates under Australian jurisdiction, all documents were evaluated against the 13 APPs under the Privacy Act 1988. Key principles addressed include APP 11 (Security of Personal Information), APP 6 (Use and Disclosure), and APP 8 (Cross-border Disclosure).

### Security of Critical Infrastructure Act 2018 (SOCI Act)
SOCI Act principles were applied as best practice for resilience, incident reporting, and risk management, covering obligations around cyber security, physical security, personnel, and business continuity.

### ASD Essential Eight
Authentication controls were evaluated against the Essential Eight maturity model, particularly Multi-Factor Authentication and Restrict Administrative Privileges.
