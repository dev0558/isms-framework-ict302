# IT Conditions of Use Policy (2870): v8 → v9

| | |
|---|---|
| **Prior version** | 2870_8 |
| **Updated version** | 2870_9 (final, November 2025), plus a 2870_10 follow-up draft |
| **Author** | Bhargav Raj Dutta |
| **Tracked changes** | 14 in v9, plus 6 in the v10 draft |

The biggest addition was **AI governance**. The prior version did not mention artificial intelligence at all. v9 adds two full sections: what you must not do with AI, and what you are allowed to do.

## Change log: v8 → v9

| # | Section | Change | Framework link |
|---|---|---|---|
| 1 | Definitions | New section defining PII, MFA and BYOD | ISO A.5.1 |
| 2 | Objectives | Removed the objective that repeated the purpose statement | Clarity |
| 3 | §1.9 | Device responsibility extended to smart watches; confidentiality added alongside integrity and security | ISO A.8.1 |
| 4 | §1.10 | Replaced the "specialist personnel only" network clause with a BYOD clause: laptops, phones and tablets allowed for study or work, subject to the ICT Security Standard | ISO A.6.7, A.8.1 |
| 5 | §1.14 | **New:** endpoint protection (e.g. antivirus) required before any device or BYOD connects | ISO A.8.7, ASD E8 |
| 6 | §1.15 | **New:** OneDrive is the approved cloud store; no third-party cloud storage | ISO A.5.23 |
| 7 | §1.16 | **New:** online activity on university systems is logged and kept for up to 6 months | ISO A.8.15 |
| 8 | §2.1 | Illegal activity now explicitly leads to disciplinary and legal action | ISO A.6.4 |
| 9 | §2.3 | Malicious-software examples updated, including password-cracking tools such as John the Ripper | ISO A.8.7 |
| 10 | §2.5 | Copyright clause extended to intellectual-property rights | ISO A.5.32 |
| 11 | §2.11 | **New:** cryptocurrency mining prohibited | ISO A.5.10 |
| 12 | §2.12 | **New:** unauthorised data exfiltration prohibited | ISO A.8.12, APP 11 |
| 13 | §2.13 | **New:** Unacceptable use of AI (7 clauses) | ISO A.5.10, APP 6, APP 11 |
| 14 | §IV | **New:** Acceptable use of AI (permitted use, transparency, data protection) | ISO A.5.10 |

### What the AI sections say

**Unacceptable (§2.13):**
- No uploading confidential data or PII to ChatGPT, Gemini, Copilot or similar tools unless authorised.
- No AI-generated assignments, quizzes or exams unless the unit coordinator allows it.
- No harmful AI content.
- No unapproved AI software, extensions or APIs.
- No training or hosting models on university infrastructure for unauthorised use.
- No scraping of university material.
- Breaches can lead to legal action.

**Acceptable (§IV):**
- AI is allowed for genuine study, operations and research: feedback, summarising, code checking.
- Staff may use approved tools such as Microsoft Copilot.
- AI use must be cited, and users remain responsible for accuracy.
- Confidential data stays out of external AI tools unless ITS approves.
- The university may monitor AI activity on its systems.

## v10 follow-up draft (+6)

| # | Section | Change |
|---|---|---|
| 15 | §1.10 | BYOD baseline: supported and patched OS, endpoint protection, device encryption, screen lock of 5 minutes or less, no confidential data without approval |
| 16 | §1.11 | MFA mandatory for all systems and remote access, with **at least two registered methods** |
| 17 | §1.12 | Approved cloud repositories named, with personal Google Drive, Dropbox and iCloud explicitly excluded |
| 18 | §1.13 | Logs kept for a **minimum** of 6 months; password values never logged |
| 19 | §1.14 | Named incident-reporting contacts (Service Desk and IT Security) |
| 20 | §2.3 | New social-engineering clause: phishing and vishing awareness, never share MFA codes |

## Still open

The NIST CSF 2.0 analysis flagged two gaps: no review cycle (GV.PO-02) and stakeholder accountability that isn't defined (GV.SC-02). The compliance mapping rated Essential Eight *application control* and *macro settings* as partial. See the [roadmap](../roadmap/next_version.md).
