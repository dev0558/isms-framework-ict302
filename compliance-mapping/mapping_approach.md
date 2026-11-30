# Compliance Mapping

## Approach

1. **Extract controls.** Pull out every discrete "must" statement that can be tested on its own.
2. **Match clauses.** Map each control to the most specific clause in each framework. Record every match when one control satisfies several frameworks.
3. **Rate alignment.** Mark each row **Full** or **Partial**, with the justification and the action required.
4. **Record gaps.** Write down the gap whenever a framework requirement isn't covered. If the requirement belongs to another document in the suite, record it as out of scope rather than as a failure.

## Australian frameworks: rows for my documents

These come from the team's compliance mapping, which covers the Essential Eight, the SOCI Act 2018 and the Australian Privacy Principles across the whole suite.

| Framework | Requirement | Document | Alignment | Note / action |
|---|---|---|---|---|
| ASD Essential Eight | Multi-factor authentication | Password Standard, Password Policy | Full | MFA on every login. Suggested: require two registered MFA methods (added in the CoU v10 draft) |
| ASD Essential Eight | Restrict administrative privileges | Password Standard | Full | Annual privileged-account review, MFA, per-type admin requirements |
| ASD Essential Eight | Patch operating systems | IT Conditions of Use | Full | §1.9 requires patched OS and software |
| ASD Essential Eight | Application control | Password Policy | Full | Default passwords must be changed on install |
| ASD Essential Eight | Application control | IT Conditions of Use | Partial | §2.3 and §2.4 restrict malware and unauthorised hardware, but there is no allow-listing |
| ASD Essential Eight | Microsoft Office macro settings | IT Conditions of Use | Partial | Keep-software-current clause, but no macro controls |
| SOCI Act 2018 | Incident response and reporting | IT Conditions of Use, Password Policy | Full | Reporting is required. Suggested: add a reporting timeframe (e.g. 24 hours) |
| SOCI Act 2018 | Access control | Password Policy | Full | MFA, strength and lockout rules per account type |
| APP 4 | Unsolicited personal information | IT Infrastructure | Partial | Secure disposal covered; unsolicited PII not addressed |
| APP 7 | Direct marketing | IT Conditions of Use | Full | Commercial use of university systems is prohibited |
| APP 10 | Quality of personal information | IT Conditions of Use | Full | PII protection clause |

**11 rows: 8 Full, 3 Partial.**

## One control, six frameworks

To show traceability, here is how one statement from the Password Standard (§3.1, "MFA must be enabled for all logins") maps across frameworks:

| Framework | Clause | How it maps |
|---|---|---|
| ISO/IEC 27001:2022 | A.8.5 Secure authentication | MFA is a secure authentication mechanism |
| NIST CSF 2.0 | PR.AA-03 | Users, services and hardware are authenticated |
| NIST SP 800-63B | 5.2.1 / AAL2 | Multi-factor authenticators for privileged access |
| ASD Essential Eight | Multi-factor authentication | Directly aligned |
| SOCI Act 2018 | Cyber-security obligations | Access control for critical systems |
| APP 11 | Security of personal information | Protects PII from unauthorised access |

A single well-written control satisfies six obligations at once. That is the core argument for mapping across frameworks instead of writing one policy per regulator.
