<p align="center">
  <img src="assets/banner.svg" alt="ISMS Framework Review: 4 documents rewritten, 57 tracked changes, 3 framework analyses, 6 frameworks mapped" width="100%">
</p>

<p align="center">
  <a href="https://dev0558.github.io/isms-framework-ict302/"><img alt="Live dashboard" src="https://img.shields.io/badge/live-dashboard-2DD4BF?style=for-the-badge"></a>
  <img alt="ISO 27001:2022" src="https://img.shields.io/badge/ISO%2027001-2022-0F1A30?style=for-the-badge">
  <img alt="NIST CSF 2.0" src="https://img.shields.io/badge/NIST%20CSF-2.0-0F1A30?style=for-the-badge">
  <img alt="NIST SP 800-63B" src="https://img.shields.io/badge/NIST-SP%20800--63B-0F1A30?style=for-the-badge">
  <img alt="ASD Essential Eight" src="https://img.shields.io/badge/ASD-Essential%20Eight-0F1A30?style=for-the-badge">
</p>

<p align="center">
  <b>Final-year capstone (ICT302), Murdoch University Dubai, 2025</b><br>
  Bachelor of IT, Cybersecurity and Digital Forensics
</p>

<p align="center">
  <a href="#the-mission">Mission</a> ·
  <a href="#my-four-documents">Documents</a> ·
  <a href="#the-password-overhaul">Password overhaul</a> ·
  <a href="#ai-governance-from-zero">AI governance</a> ·
  <a href="#scorecards">Scorecards</a> ·
  <a href="#client-review">Client review</a> ·
  <a href="#whats-next">Roadmap</a> ·
  <a href="#play-auditor">Play auditor</a>
</p>

---

## The mission

The brief was a simulated enterprise engagement. A university's ISMS had 21 governance documents, some untouched since 2010. Our team had to audit them, find the gaps, and rewrite them against current frameworks. Think internal GRC team, not pen-test.

**I owned four documents end to end**, plus an original NIST SP 800-63B gap analysis. I also wrote the rows for those documents in the team's NIST CSF 2.0 gap analysis and Australian compliance mapping.

| Whole suite (team) | |
|---|---|
| Documents reviewed | **21** (about 25,800 words) |
| NIST CSF 2.0 assessments | **108** across 19 documents, **44 gaps** |
| Australian compliance rows | **51** (Essential Eight, APPs, SOCI): 16 Full, 30 Partial, 5 None |

<p align="center"><img src="assets/suite-map.svg" alt="Map of the 21-document ISMS suite across six domains, with my four documents highlighted" width="100%"></p>

> The policy documents themselves remain institutional property and are not in this repo. What's here is my analysis, change documentation and method.

## My four documents

| Document | Version | Changes | Headline |
|---|---|---|---|
| [Password Standard](changes/password_standard_changes.md) | v2 → v3 | **19** | Longer minimums, longer lockouts, MFA with no admin exemptions, three new sections |
| [Password Policy](changes/password_policy_changes.md) | v3 → v4 | **14** | "Should" becomes "must", indicator-of-compromise response, procedure moved into the Standard |
| [IT Conditions of Use](changes/conditions_of_use_changes.md) | v8 → v9 | **14** (+6 in v10 draft) | First-ever AI rules, BYOD, endpoint protection, cloud and exfiltration controls |
| [IT Infrastructure Policy](changes/infrastructure_policy_changes.md) | v1 → v2 | **10** | Segmentation, vulnerability assessment, BCP/DR, 180-day logs |
| **Total** | | **57** | Every change verified against the submitted document |

<p align="center"><img src="assets/review-pipeline.svg" alt="Five-phase review method: baseline, map, find gaps, remediate, trace" width="100%"></p>

## The password overhaul

The Password Standard is a set of eight tables, one per account type. That makes it easy to see what moved:

<p align="center"><img src="assets/password-standard-before-after.svg" alt="Dumbbell chart of minimum password length and lockout duration per account type, v2 versus v3" width="100%"></p>

- **Length:** standard users 8 → 12, privileged admins 12 → 15, Finance1 and HR Core application accounts 8 → 12.
- **Lockouts:** 30 minutes → 40–60 minutes, with lockouts on admin and service accounts flagged to IT.
- **MFA:** required on every login (new §3). AD administrators lost their exemption.
- **Three new sections:** Privileged Account Controls, Multi-Factor Authentication, and Monitoring & Alerts.
- **Policy cleanup:** in the Password Policy, compromise or any *indicator of compromise* now forces a change, and IT **must** reset or suspend. Privileged accounts must use the password manager, and admin accounts are reviewed every year.

## AI governance from zero

The Conditions of Use policy (v8) did not mention AI at all. v9 adds two sections:

| Not allowed (§2.13) | Allowed (§IV) |
|---|---|
| Uploading confidential data or PII to ChatGPT, Gemini, Copilot and similar tools without authorisation | Study, research and operations: feedback, summaries, code checks |
| AI-generated assignments or exams, unless the unit coordinator permits it | Approved staff tools such as Microsoft Copilot |
| Unapproved AI software, extensions or APIs | Use must be cited; the user remains accountable for accuracy |
| Training or hosting models on university infrastructure without authorisation | Confidential data stays out of external tools unless ITS approves |
| Scraping university material | The university may monitor AI use |

The same revision added endpoint protection before network access, OneDrive-only storage, 6-month activity logging, and bans on crypto mining and data exfiltration.

## Scorecards

### NIST SP 800-63B: [full analysis](gap-analysis/nist_800_63b_password_gap_analysis.md)

<p align="center"><img src="assets/nist-800-63b-scorecard.svg" alt="NIST SP 800-63B scorecard: 7 gaps in 8 controls, 2 implemented, 3 partial, 2 carried to next version" width="100%"></p>

### NIST CSF 2.0 and Australian frameworks: [CSF findings](gap-analysis/nist_csf_2_findings.md) · [compliance map](compliance-mapping/mapping_approach.md)

<p align="center"><img src="assets/framework-coverage.svg" alt="NIST CSF 2.0: 18 checks, 9 gaps. Australian compliance map: 11 rows, 8 full, 3 partial" width="100%"></p>

## Client review

In November 2025 the client's ITS reviewer reviewed my Password Policy.

**What landed:**
- the emphasis on cyber-hygiene awareness
- stronger instructions on temporary passwords
- clearer password-manager references

**What they asked for next:**
- full NIST SP 800-63B alignment:
  - no periodic expiry
  - passphrases over composition rules
  - mandatory breached-password screening
  - MFA as the policy-level default
  - resets tied to an identity-proofing standard
- all configuration parameters moved into the Standard
- an editorial pass: consistent terminology, grammar, de-duplicated links, and authoritative references for prescriptive statements

That matches the direction of my 800-63B gap analysis, which became the plan for the next version. Every point is now a numbered roadmap item.

| Client asked for | Roadmap |
|---|---|
| Remove periodic expiry | #1, #7 |
| Mandatory breached-password screening | #2 |
| Passphrases and length over composition | #4 |
| MFA as the policy-level default | #5 |
| Resets tied to identity proofing (SP 800-63A) | #6 |
| Configuration parameters in the Standard, principles in the Policy | #8 |
| Terminology, grammar, links, authoritative references | #12 |

## What's next

Not every gap could be closed in one term. Instead of quietly dropping the rest, I turned them, plus every point from the client review, into a prioritised [**v-next roadmap**](roadmap/next_version.md) of 22 items. The top five:

1. **Remove scheduled password rotation** (still 90 / 365 days in v3). SP 800-63B says it weakens passwords.
2. **Add breached-password screening.** This is the control that replaces rotation.
3. **Fix the Azure AD admin row** (min 8 / max 12). It's the most powerful account with the weakest rule.
4. **Drop composition rules** in favour of length and passphrases.
5. **Add encryption and asset inventory to the Infrastructure Policy.** These are CSF PR.DS-02 and ID.AM.

## Play auditor

The [**live dashboard**](https://dev0558.github.io/isms-framework-ict302/) lets you:

- search all 57 changes
- explore the whole 21-document suite: register, 44 CSF gaps and 51 compliance rows
- flip between account types
- tick off roadmap items and watch the maturity meter climb
- play an eight-question "compliant or not?" quiz

Here's a preview. Decide first, then expand to check.

<details>
<summary><b>1.</b> "Administrator passwords <i>should</i> be stored in the password manager." Compliant?</summary>

**No.** Auditors read "should" as optional. v4 of the policy says **must** (§3.1).
</details>

<details>
<summary><b>2.</b> "All accounts must change their password every 90 days." Compliant with SP 800-63B?</summary>

**No.** NIST advises against scheduled expiry: users make small, predictable changes. Change on evidence of compromise instead. This is roadmap item #1.
</details>

<details>
<summary><b>3.</b> A lecturer pastes a spreadsheet of student IDs into a public chatbot to tidy it up. Allowed?</summary>

**No.** Conditions of Use v9 §2.13.1 forbids putting PII into AI platforms unless authorised (APP 11).
</details>

<details>
<summary><b>4.</b> "MFA is required on every login, with no exemption for AD administrators." Compliant?</summary>

**Yes.** Password Standard v3 §3.1 and the AD admin table. Aligns with SP 800-63B 5.2.1 and Essential Eight MFA.
</details>

## Repository map

```
isms-framework-ict302/
├── README.md
├── docs/index.html                          interactive dashboard (GitHub Pages)
├── assets/                                  SVG graphics used in this README
├── changes/
│   ├── password_standard_changes.md         19 changes, v2 → v3
│   ├── password_policy_changes.md           14 changes, v3 → v4
│   ├── conditions_of_use_changes.md         14 changes + 6 draft, v8 → v9/v10
│   └── infrastructure_policy_changes.md     10 changes, v1 → v2
├── gap-analysis/
│   ├── nist_800_63b_password_gap_analysis.md
│   └── nist_csf_2_findings.md             18 checks on my documents
├── compliance-mapping/
│   └── mapping_approach.md                  E8 · SOCI · APPs + traceability
├── methodology/
│   ├── framework_overview.md
│   └── review_methodology.md
└── roadmap/
    └── next_version.md                      22 open items, incl. client review
```

## Skills on show

GRC and policy writing · ISO/IEC 27001:2022 Annex A · NIST CSF 2.0 · NIST SP 800-63B · ASD Essential Eight · Australian Privacy Principles · SOCI Act 2018 · gap analysis · compliance traceability · policy versus standard versus procedure design · AI acceptable-use governance

## Acknowledgement of Country

I acknowledge that Murdoch University is situated on the lands of the Whadjuk and Binjareb Noongar people, the Traditional Custodians of the boodjar (country) on which the university stands. I pay my respects to their enduring and dynamic culture and to Noongar Elders past and present. That country has been a place of learning for thousands of years, and this project, completed through Murdoch University Dubai, is part of that continuing tradition.

## Author

**Bhargav Raj Dutta**, Founder & CEO, Bytebash · Murdoch University Dubai, Class of 2025

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square)](https://linkedin.com/in/bhargavrajdutta)
[![GitHub](https://img.shields.io/badge/GitHub-dev0558-181717?style=flat-square)](https://github.com/dev0558)
