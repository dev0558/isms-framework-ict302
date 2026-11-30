# IT Infrastructure Policy (2861): v1 → v2

| | |
|---|---|
| **Prior version** | 2861_1 |
| **Updated version** | 2861_2 |
| **Author** | Bhargav Raj Dutta |
| **Date** | October 2025 |
| **Tracked changes** | 10 |

v1 was mostly an equipment-lifecycle and disposal document, with buy-out formulas and donation rules. v2 refocuses it on security: physical access, segmentation, vulnerability assessment, continuity and logging. Procedural detail is left to the documents that already own it.

## Change log

| # | Section | Before (v1) | After (v2) | Framework link |
|---|---|---|---|---|
| 1 | §1.1–1.3 | Lock office doors; lock away portable drives; data centres locked | Physical controls scaled to **information classification**; physical access control for all ICT assets; data-centre access restricted, monitored and authorised | ISO A.7.1, A.7.2 |
| 2 | §1.6 | (none) | **Network segmentation:** staff on a separate network from students and visitors | ISO A.8.22 |
| 3 | §1.7 | (none) | **Annual vulnerability assessment** of critical infrastructure by the ICT Security Team | ISO A.8.8, ASD E8 |
| 4 | §2.3 | Available "as close as possible to 99.9%" of the time, 24/7 | Designed for 24/7 availability without disruption | ISO A.8.14 |
| 5 | §2.5 | (none) | **Business continuity and disaster recovery plans** for infrastructure | ISO A.5.29, A.5.30, SOCI |
| 6 | §2.6 | (none) | **System logs kept for at least 180 days** | ISO A.8.15 |
| 7 | §3.1 | Disposal "should" follow Policy 1102 | Disposal **must** follow Policy 1102 | Enforceable language |
| 8 | §3 | Phone buy-out formula, Guild and student sales, income, hazardous-substance and donation rules | Removed from the policy; covered by the Fixed Asset Disposal Procedure (1102a) | Policy versus procedure split |
| 9 | §4.1 | Seven-item list of changes needing Director approval; four notice clauses | All communications-infrastructure changes **approved, documented and assessed for security impact** under change management | ISO A.8.32 |
| 10 | §5.5 | (none) | Lifecycle replacement must consider sustainability and data-at-rest security | ISO A.7.14 |

## Still open

The NIST CSF 2.0 analysis found the most gaps in this document (4 of 5 checks):

- No encryption requirement (PR.DS-02)
- No hardware inventory (ID.AM-01)
- No software inventory (ID.AM-02)
- No review cycle (GV.PO-02)

Change #4 also swapped a measurable 99.9% target for a statement that can't be measured, so it should get a number back.

These are the main items for the next version in the [roadmap](../roadmap/next_version.md).
