# Review Methodology

**Author:** Bhargav Raj Dutta
**Project:** ICT302 ISMS Framework Review

---

## Approach

Each document went through a five-phase review process:

### Phase 1: Baseline Capture
Read the prior version in full. Cataloged all existing controls, sections, and governance metadata. Identified the document type (policy, standard, procedure, guideline) and its relationship to other documents in the ISMS suite.

### Phase 2: Framework Mapping
Mapped each existing control to the relevant clauses in ISO 27001:2022, NIST CSF 2.0, NIST SP 800-63B, APPs, and SOCI Act. This identified which frameworks the document should be aligned to and which controls were in scope.

### Phase 3: Gap Identification
Compared existing controls against current framework requirements. Gaps were classified as:

**Missing:** The control does not exist at all in the prior version.
**Weak:** The control exists but does not meet the framework requirement (e.g., password length below NIST minimum).
**Outdated:** The control references deprecated practices (e.g., forced password rotation).
**Ambiguous:** The control uses non-enforceable language ("should" instead of "must").

### Phase 4: Remediation
Authored specific changes to close each gap. Every change was:

Numbered sequentially in a formal change history table. Linked to the section it affects. Written in active voice with enforceable "must" language. Designed to align with at least one target framework clause.

### Phase 5: Traceability
Produced documentation linking each change to the gap it resolves and the framework clause it satisfies. This enables auditors to trace any control from its policy source through to its regulatory reference.

## Quality Criteria Applied

**Enforceability:** Every mandatory control uses "must" rather than "should" or "may."

**Specificity:** Vague requirements replaced with specific, testable criteria where possible.

**Consistency:** Unified terminology across all documents (e.g., standardized on "users" rather than mixing "staff," "members," "personnel").

**Currency:** All controls reflect 2024-2025 threat landscape and framework versions.

**Traceability:** Every change linked to a framework clause and tracked in formal change history.

**Honesty:** A recommendation is not reported as a change until it appears in the submitted document. Anything still open goes to the [roadmap](../roadmap/next_version.md).

![Review pipeline](../assets/review-pipeline.svg)
