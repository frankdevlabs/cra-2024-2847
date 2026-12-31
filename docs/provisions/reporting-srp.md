# Reporting duty and single reporting platform (Articles 14 to 17)

**Tracked because:** it is the first manufacturer duty that already applies, and two other files want to change how it works.

## Where it stands

- **CRA:** the duty applies since **11 September 2026**, also for products sold earlier.
- **ENISA:** its single reporting platform is [live since 11 September 2026](https://www.enisa.europa.eu/news/the-cra-single-reporting-platform-is-launched) at [portal.cra-srp.enisa.europa.eu](https://portal.cra-srp.enisa.europa.eu/); [upgraded to version 1.6 on 15 December 2026](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp) (what changed is not yet documented; the guidance is being updated).
- **Commission:** the rules on holding back a notification are final — [Delegated Regulation (EU) 2026/881](../../extracts/implementation/DR-2026-881_delaying-notifications-art14_final.md#article-3). No implementing act on the format of notifications has been adopted.
- **Netherlands:** the national desk is at the NCSC. The [implementing act](../netherlands.md) is still in the Eerste Kamer, so fines are not yet possible.
- **Medical devices:** have their own proposal. Commission: 30 days. Parliament: 24 hours — [below](#medical-devices).

## Current law

No product rule required makers to report exploited vulnerabilities. The NIS2 Directive has the same rhythm (24 hours, 72 hours, one month), but for **organisations** with a significant incident, not for products ([Directive (EU) 2022/2555](http://data.europa.eu/eli/dir/2022/2555/oj), Article 23(4)). One event can trigger both.

## Adopted text

> "A manufacturer shall notify any actively exploited vulnerability contained in the product with digital elements that it becomes aware of simultaneously to the CSIRT designated as coordinator, in accordance with paragraph 7 of this Article, and to ENISA."

Text: [Article 14(1)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14-1). The same goes for a **severe incident** affecting the security of the product ([Article 14(3)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14-3), defined in [14(5)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14-5)).

| Step | Exploited vulnerability | Severe incident |
|---|---|---|
| Early warning | 24 hours after becoming aware | 24 hours after becoming aware |
| Notification | 72 hours after becoming aware | 72 hours after becoming aware |
| Final report | 14 days after a fix or mitigation is available | One month after the 72-hour notification |

Text: [Article 14(2)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14-2) and [14(4)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14-4).

- **Where:** at the desk of the Member State of main establishment; ENISA sees it at the same time ([Article 14(7)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14-7)).
- **Users:** affected users must be told ([Article 14(8)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14-8)).
- **Holding back:** the CSIRT may delay sharing with other countries, for example when a fix is expected within 72 hours ([2026/881, Article 3](../../extracts/implementation/DR-2026-881_delaying-notifications-art14_final.md#article-3)) or when another CSIRT is compromised ([Article 4](../../extracts/implementation/DR-2026-881_delaying-notifications-art14_final.md#article-4)).
- **Publicity:** a CSIRT may inform the public about an incident, after consulting the maker ([Article 17(2)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-17-2)).
- **Fines:** micro and small enterprises are not fined for missing the 24-hour deadline ([Article 64(10)](../../extracts/adopted/REG-2024-2847_delegation-penalties-art61-65.md#article-64-10)).

## What the guidance says

- **When the clock starts:** when the maker, after a first assessment, "has a reasonable degree of certainty that" its product is affected ([paragraph 213](../../extracts/implementation/GL-2026-6013_guidance-art26_final.md#para-213)).
- **No end date:** "the reporting obligations continue to apply after a product with digital elements is no longer supported" ([paragraph 210](../../extracts/implementation/GL-2026-6013_guidance-art26_final.md#para-210)).
- **Not retroactive:** exploitation already known before 11 September 2026 need not be reported ([paragraph 217](../../extracts/implementation/GL-2026-6013_guidance-art26_final.md#para-217)).
- **Components:** the maker reports an exploited vulnerability in a third-party part of its own product ([paragraph 218](../../extracts/implementation/GL-2026-6013_guidance-art26_final.md#para-218)).

<a id="stewards"></a>

## Open-source stewards

Stewards report from **11 December 2027**, not from September 2026, according to the [Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) and ENISA. See [open source](open-source.md).

<a id="medical-devices"></a>

## Medical devices: a parallel duty

Medical devices are outside the CRA. The Commission proposed a comparable duty in the medical devices rules (COM(2025) 1023, file 2025/0404).

| | Commission, 16 December 2025 | Parliament, 16 December 2026 |
|---|---|---|
| Deadline | [Not later than 30 days](../../extracts/proposals/COM-2025-1023_mdr-cyber-reporting.md#article-87a) | [Within 24 hours of becoming aware](../../extracts/proposals/TA-10-2026-0433_mdr-cyber-reporting.md#article-87a) |
| Route | Eudamed | Eudamed |
| Requirements | Reporting only | Also the CRA product requirements for [connected devices](../../extracts/proposals/TA-10-2026-0433_mdr-cyber-reporting.md#annex-i-17-4a) |

The Council has no position yet.

<a id="digital-omnibus"></a>

## Digital omnibus: one entry point

The Commission wants one entry point for incident reports under several laws, built on the CRA platform (COM(2025) 837, file 2025/0360). The Council prefers an ENISA information point next to national entry points. Followed in the [digital omnibus tracker](https://github.com/frankdevlabs/digital-omnibus-2025-0360/blob/main/docs/provisions/cyber-single-entry-point.md).

## Status

**In force and applicable since 11 September 2026.** See the [pipeline](../pipeline.md).

## Open questions

- Will the postponement asked for by industry come? The Commission has made **no proposal**; the duty already applies. See [fault lines](../fault-lines.md#stop-the-clock).
- Voluntary reports under [Article 15](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-15) were not possible on the platform at launch — reported, not confirmed.
- How many reports come in? No ENISA figures were found. Its first trend report is due within 24 months ([Article 17(3)](../../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-17-3)).

## History

- **15 December 2026:** ENISA upgrades the single reporting platform to [version 1.6](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp); the content of the change is not yet documented.
- **16 December 2026:** Parliament wants 24 hours for medical devices — [text](../../extracts/proposals/TA-10-2026-0433_mdr-cyber-reporting.md#article-87a).
- **21 October 2026:** Council mandate on the digital omnibus, ST 14756/26.
- **11 September 2026:** the duty starts to apply; the platform goes live.
- **10 May 2026:** the rules on holding back notifications enter into force — [text](../../extracts/implementation/DR-2026-881_delaying-notifications-art14_final.md).
- **16 December 2025:** the Commission proposes the medical devices duty — [text](../../extracts/proposals/COM-2025-1023_mdr-cyber-reporting.md#article-87a).
