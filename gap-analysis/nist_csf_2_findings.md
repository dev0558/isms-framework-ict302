# NIST CSF 2.0 Findings: My Four Documents

The team ran a function-by-function NIST CSF 2.0 gap analysis across the whole ISMS suite. These are the **18 checks** that cover my four documents.

![Framework coverage](../assets/framework-coverage.svg)

## Checks

| CSF 2.0 ID | Outcome | Document | Gap? | Finding | Recommendation |
|---|---|---|---|---|---|
| GV.PO-01 | Risk policy established | IT Conditions of Use | No | (none) | (none) |
| GV.PO-02 | Policy reviewed and updated | IT Conditions of Use | **Yes** | No review cycle | Add a review timeframe |
| GV.PO-02 | Policy reviewed and updated | IT Infrastructure | **Yes** | No review cycle | Add a review cycle |
| GV.PO-02 | Policy reviewed and updated | Password Policy | No | (none) | (none) |
| GV.PO-02 | Policy reviewed and updated | Password Standard | **Yes** | Requirements are not reviewed regularly | Review the standard every 6 months |
| GV.SC-02 | Roles for suppliers and partners | IT Conditions of Use | **Yes** | Stakeholders are named, but accountability is not defined | Rewrite the accountability clauses |
| ID.AM-01 | Hardware inventory | IT Infrastructure | **Yes** | Lifecycle covered, but no inventory control | Add hardware asset management |
| ID.AM-02 | Software inventory | IT Infrastructure | **Yes** | Software inventory not mentioned | Add software asset management |
| PR.AA-01 | Identities and credentials managed | Password Policy | **Yes** | Relies on passwords, no access-control rules | Add an IAM principle |
| PR.AA-01 | Identities and credentials managed | Password Standard | No | (none) | (none) |
| PR.AA-05 | Access permissions defined | Password Standard | No | (none) | (none) |
| PR.AT-01 | Personnel get awareness training | IT Conditions of Use | No | (none) | (none) |
| PR.DS-02 | Data in transit protected | IT Conditions of Use | No | (none) | (none) |
| PR.DS-02 | Data in transit protected | IT Infrastructure | **Yes** | No encryption requirement | Add encryption |
| PR.PS-04 | Logs generated and available | Password Policy | **Yes** | Logs captured, but no owner defined | Name a log owner for retention |
| DE.AE-02 | Adverse events analysed | IT Conditions of Use | No | (none) | (none) |
| RS.MA-02 | Incidents triaged | IT Conditions of Use | No | (none) | (none) |
| RC.RP-01 | Recovery plan executed | IT Infrastructure | No | (none) | (none) |

## By function

| Function | Checks | Gaps |
|---|---|---|
| Govern | 6 | 4 |
| Identify | 2 | 2 |
| Protect | 7 | 3 |
| Detect | 1 | 0 |
| Respond | 1 | 0 |
| Recover | 1 | 0 |
| **Total** | **18** | **9** |

## By document

| Document | Checks | Gaps |
|---|---|---|
| IT Infrastructure Policy | 5 | 4 |
| IT Conditions of Use Policy | 7 | 2 |
| Password Policy | 3 | 2 |
| Password Standard | 3 | 1 |

**The pattern:** most gaps are in **Govern** (review cycles, accountability) and **Identify** (asset inventory). Those are the "boring" controls that make the technical ones auditable. All 9 gaps are tracked in the [roadmap](../roadmap/next_version.md).
