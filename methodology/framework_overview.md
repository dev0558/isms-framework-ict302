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

I owned four governance documents end to end, plus one original analysis:

1. Password Policy (policy-level authentication governance)
2. Password Standard (technical implementation requirements per account type)
3. IT Infrastructure Policy (infrastructure security, availability, and lifecycle)
4. IT Conditions of Use (acceptable and unacceptable use of IT systems)
5. NIST SP 800-63B Gap Analysis of the Password Standard (original work)

I also completed the rows for these documents in the team's NIST CSF 2.0 gap analysis and Australian compliance mapping.

For each document, I reviewed every clause against the target frameworks, wrote the remediations, logged every change, and moved to enforceable "must" language. Gaps that could not be closed within the term are tracked in the [roadmap](../roadmap/next_version.md).

## Frameworks Used

### ISO/IEC 27001:2022
The primary governance framework. I mapped changes across Annex A domains: organizational controls (A.5), people controls (A.6), physical controls (A.7), and technological controls (A.8). Key controls addressed include A.5.17 (Authentication Information), A.8.5 (Secure Authentication), A.8.20 (Network Security), A.5.10 (Acceptable Use), and A.5.29 (ICT Continuity).

### NIST Cybersecurity Framework 2.0
My 17 CSF 2.0 checks cover all six functions (Govern, Identify, Protect, Detect, Respond and Recover). Most of the 9 gaps are in Govern and Identify. See [the findings](../gap-analysis/nist_csf_2_findings.md).

### NIST SP 800-63B Digital Identity Guidelines
The primary framework for the password work. My section-level gap analysis found 7 gaps in 8 controls. v3 implemented 2 (MFA everywhere, change on compromise) and partly implemented 3 (length, max length, lockout). The other 2 (no rotation, breach screening) are on the roadmap.

### Australian Privacy Principles (APPs)
Because the institution operates under Australian jurisdiction, the team's compliance mapping assessed the APPs under the Privacy Act 1988. My documents map to APP 4, APP 7 and APP 10, and the new AI and data-exfiltration clauses support APP 6 and APP 11.

### Security of Critical Infrastructure Act 2018 (SOCI Act)
SOCI Act principles were applied as best practice. My documents map fully to the incident-reporting and access-control obligations.

### ASD Essential Eight
Six Essential Eight rows cover my documents (4 Full, 2 Partial), led by Multi-Factor Authentication and Restrict Administrative Privileges.
