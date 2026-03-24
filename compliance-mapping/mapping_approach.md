# Compliance Mapping Approach

**Author:** Bhargav Raj Dutta
**Project:** ICT302 ISMS Framework Review

---

## Overview

This document describes the methodology used to map ISMS policy controls across five regulatory frameworks simultaneously. The mapping demonstrates how a single set of governance documents can satisfy multiple compliance obligations through traceability matrices.

## Frameworks Mapped

| Framework | Scope | Key Areas Addressed |
|---|---|---|
| ISO/IEC 27001:2022 | Annex A controls (93 total across 4 domains) | Authentication, access control, cryptography, network security, physical security, acceptable use, incident response, business continuity |
| NIST CSF 2.0 | 6 functions, multiple categories and subcategories | Protect (access control, data security, awareness), Detect (monitoring, scanning), Respond (planning, communication), Recover (planning) |
| NIST SP 800-63B | Sections 4 through 5 (authentication lifecycle) | Password length, passphrase support, breach screening, no rotation, MFA, rate limiting, credential storage, logging |
| Australian Privacy Principles | All 13 APPs | APP 1 (transparency), APP 6 (use/disclosure), APP 8 (cross-border), APP 11 (security), APP 12 (access), APP 13 (correction) |
| SOCI Act 2018 | Risk management, incident reporting, resilience | Cyber security, physical security, personnel, supply chain, business continuity |

## Mapping Process

### Step 1: Control Extraction
For each updated document, I extracted every discrete control statement (a "must" requirement that can be independently tested).

### Step 2: Framework Clause Identification
Each control was matched to the most specific applicable clause in each framework. Where a control satisfied multiple frameworks, all mappings were recorded.

### Step 3: Coverage Assessment
For each framework, I calculated:

**Controls mapped:** How many framework clauses are addressed by the documents I worked on.

**Coverage percentage:** Mapped controls divided by total framework controls.

**Implementation status:** Whether the control is fully implemented, partially addressed, or not addressed.

### Step 4: Gap Documentation
Where framework requirements were not covered by any document in my scope, I documented the gap. Some gaps were outside my assigned documents (e.g., HR-specific controls) and were noted as out of scope rather than remediation failures.

## Coverage Results

| Framework | Controls/Clauses in Scope | Addressed by My Documents | Coverage |
|---|---|---|---|
| ISO 27001:2022 Annex A | 93 | 33 | 35% (limited by 5-document scope) |
| NIST CSF 2.0 | Full framework | 25 subcategories | Across all 6 functions |
| NIST SP 800-63B | 17 requirements | 16 | 94% |
| Australian Privacy Principles | 13 | 13 (10 full, 3 partial) | 100% addressed |
| SOCI Act 2018 | 13 obligations | 12 full, 1 partial | 92% |

Note: ISO 27001 coverage of 35% reflects the fact that I worked on 5 documents out of a larger 22-document ISMS suite. The full suite provides broader coverage. My documents specifically address the technological and organizational control domains most heavily.

## Example Traceability

To illustrate the mapping approach, here is how a single control traces across frameworks:

**Control: "MFA is mandatory for all systems"**

| Framework | Clause | How It Maps |
|---|---|---|
| ISO 27001:2022 | A.8.5 Secure Authentication | MFA is a secure authentication mechanism |
| NIST CSF 2.0 | PR.AC-7 Authentication | Users and devices are authenticated |
| NIST SP 800-63B | Section 5.2.1 | MFA required for privileged accounts |
| APPs | APP 11 Security of Personal Information | MFA protects PII from unauthorized access |
| SOCI Act | Cyber Security Obligation | MFA is a cyber security control for critical systems |
| ASD Essential Eight | Multi-Factor Authentication | Directly aligned control |

This demonstrates how one policy statement can simultaneously satisfy six framework requirements, which is the core value of a multi-framework compliance mapping approach.
