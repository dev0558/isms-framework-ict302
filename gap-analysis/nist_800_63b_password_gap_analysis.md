# Gap Analysis: Password Standard vs NIST SP 800-63B

| | |
|---|---|
| **Framework** | NIST SP 800-63B Digital Identity Guidelines (authenticator requirements) |
| **Document assessed** | Password Standard 3051_2 |
| **Remediated in** | Password Standard 3051_3 and Password Policy 3050_4 |
| **Assessor** | Bhargav Raj Dutta |
| **Date** | November 2025 |

![Scorecard](../assets/nist-800-63b-scorecard.svg)

## Method

Each SP 800-63B requirement was checked against v2 for three things: is it present, is it adequate, and does it match the guidance. Every gap got a recommendation. The **Status** column then records honestly how much of that recommendation made it into the submitted v3.

## Results

| NIST § | Control | Gap in v2? | What was wrong | Recommendation | Status in v3 |
|---|---|---|---|---|---|
| 5.1.1.1 | Minimum length | Yes | 8 characters for standard users, Azure admins and application accounts | Raise minimums, favour length | **Partial.** Standard users 8→12, privileged admins 12→15, Finance1 and HR Core 8→12. Azure AD admin still 8 |
| 5.1.1.2 | Max length ≥ 64 | Yes | Not stated as a principle; Azure admin capped at 12 | Accept ≥ 64, up to 127 | **Partial.** 127 on 7 of 8 account types; Azure admin still 12 |
| 5.1.1.2 | Spaces and full ASCII | No | (none) | (none) | No gap |
| 5.1.1.2 | Breached / blocklist screening | Yes | No check against breached, dictionary or sequential passwords | Mandatory screening at creation and change | **Next version.** Not in v3 |
| 5.1.1.2 | No periodic expiry | Yes | 90-day and 365-day rotation leads to predictable patterns | Event-driven change only | **Next version.** Rotation still in v3, and a 6-month limit was added for past users |
| 5.1.1.2 | Change on compromise | Yes | No clear response when compromise is suspected | Immediate change on suspected compromise | **Done.** Policy §2.2.4: any indicator of compromise triggers a change, and IT must reset or suspend |
| 5.2.1 | MFA for privileged accounts | Yes | Privileged accounts could be exempted from MFA | MFA on all accounts | **Done.** Standard §3.1 requires MFA on every login; AD admins have no exemption |
| 5.2.2 | Rate limiting | Yes | Short 30-minute lockouts, no alerting | Throttling, progressive lockout, alerting | **Partial.** Lockouts 40–60 min, automated alerts and weekly review (§4); no throttling or CAPTCHA |

## Summary

| Metric | Value |
|---|---|
| Controls assessed | 8 |
| Gaps found | 7 |
| Implemented in v3 | 2 |
| Partially implemented | 3 |
| Carried to the next version | 2 |

## Takeaways

**Rotation is the biggest remaining gap.** NIST is explicit that scheduled expiry makes passwords weaker, because users make small, predictable changes. v3 kept 90-day and 365-day rotation. Removing it is the first item on the [roadmap](../roadmap/next_version.md), together with breached-password screening, which should replace it.

**One composition decision went the wrong way.** v3 moved several account types from "3 of 4 character classes" to "all 4". SP 800-63B recommends *against* composition rules and prefers length plus screening. The next version should drop them.

**MFA was the clearest win.** Making MFA apply to every login, with no exemption for AD administrators, closes the gap that matters most in practice.
