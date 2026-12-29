# What changed — every tracked provision

Companion to the table in [`STATUS.md`](../STATUS.md), which holds only the headline rows. The same rows are in
[`data/positions.csv`](../data/positions.csv). Two comparisons: the law **before** the Cyber Resilience Act (CRA) against the CRA, and
the CRA against acts and proposals that **change** it.

<a id="law-before"></a>
## Law before the CRA → Regulation (EU) 2024/2847

"Current law" is the law that applied, or still applies, without the CRA. For connected products in general that was next to nothing.

| Provision | Current law | Adopted act |
|---|---|---|
| [Scope](provisions/scope-exclusions.md) | Cybersecurity rules only for [internet-connected radio equipment](../extracts/prior-law/DR-2022-30_radio-equipment-cybersecurity.md#article-1); safety law looks at cyber only where it affects safety | All hardware and software with a data connection, unless excluded — [Art 2(1)](../extracts/adopted/REG-2024-2847_general-provisions-art1-5.md#article-2-1) |
| [Product classes](provisions/product-classes.md) | None | Default, important (class I and II) and critical — [Annex III](../extracts/adopted/REG-2024-2847_product-classes-art6-12.md#annex-iii), [Annex IV](../extracts/adopted/REG-2024-2847_product-classes-art6-12.md#annex-iv) |
| [Product requirements](provisions/essential-requirements.md) | Radio equipment: protect the network, personal data and against fraud | 13 requirements for every product, based on a risk assessment — [Annex I, Part I](../extracts/adopted/REG-2024-2847_essential-requirements-annex1-2.md#annex-i-part-i) |
| [Security updates](provisions/essential-requirements.md) | No fixed period | Support period of at least five years, or shorter if the product is used for less time — [Art 13(8)](../extracts/adopted/REG-2024-2847_manufacturers-art13.md#article-13-8) |
| [Manufacturer duties](provisions/manufacturer-obligations.md) | Only for products with their own EU act; none for software sold alone | Risk assessment, component checks, technical file, CE marking, contact point — [Art 13](../extracts/adopted/REG-2024-2847_manufacturers-art13.md#article-13) |
| [Reporting](provisions/reporting-srp.md) | NIS2: significant incidents of **organisations** | Exploited vulnerabilities and severe incidents of **products**: 24 hours, 72 hours, final report — [Art 14](../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14) |
| [Reporting platform](provisions/reporting-srp.md) | None at EU level | One platform run by ENISA — [Art 16](../extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-16) |
| [Open source](provisions/open-source.md) | No rules | Light duties for stewards, no fines — [Art 24](../extracts/adopted/REG-2024-2847_open-source-art24-26.md#article-24) |
| [Importers and distributors](provisions/importers-distributors.md) | Checks for safety, not for cybersecurity | Must check before they sell — [Art 19](../extracts/adopted/REG-2024-2847_importers-distributors-art18-23.md#article-19), [20](../extracts/adopted/REG-2024-2847_importers-distributors-art18-23.md#article-20) |
| [Conformity assessment](provisions/conformity-standards.md) | Radio equipment only | Self-assessment, or a notified body for important and critical products — [Art 32](../extracts/adopted/REG-2024-2847_conformity-art27-34.md#article-32) |
| [Notified bodies](provisions/notified-bodies.md) | None for cybersecurity in general | Notification per Member State — [Art 35 to 51](../extracts/adopted/REG-2024-2847_notified-bodies-art35-51.md#article-35) |
| [Fines](provisions/market-surveillance-fines.md) | None at EU level | Up to EUR 15 million or 2.5% of turnover — [Art 64](../extracts/adopted/REG-2024-2847_delegation-penalties-art61-65.md#article-64) |
| [Public procurement](provisions/transitional-procurement.md) | No rule | Buyers take Annex I into account — [Art 5(2)](../extracts/adopted/REG-2024-2847_general-provisions-art1-5.md#article-5-2) |
| [Existing products](provisions/transitional-procurement.md) | Not applicable | Outside the CRA until a substantial modification, except for reporting — [Art 69(2)](../extracts/adopted/REG-2024-2847_final-provisions-art66-71.md#article-69-2), [69(3)](../extracts/adopted/REG-2024-2847_final-provisions-art66-71.md#article-69-3) |

<a id="later-changes"></a>
## The CRA → adopted changes

| Provision | CRA as published | Changed by |
|---|---|---|
| [Scope: light vehicles](provisions/scope-exclusions.md) | Two- and three-wheel vehicles inside the scope | Excluded, except cycles with pedals in class L1e — [Delegated Regulation (EU) 2025/1535](../extracts/implementation/DR-2025-1535_vehicles-art2_final.md#article-1) |
| [Health record systems](provisions/manufacturer-obligations.md) | The CRA's own technical file and assessment procedure | Technical file and assessment follow the health data rules, from 26 March 2027 — [Regulation (EU) 2025/327, Art 104](../extracts/adopted/REG-2025-327_cra-amendments-art104.md#article-104) |
| [Radio equipment](provisions/transitional-procurement.md) | Overlap with Delegated Regulation (EU) 2022/30 | The older rules end on 11 December 2027 — [Delegated Regulation (EU) 2026/339](../extracts/implementation/DR-2026-339_repeal-red-2022-30_final.md#article-1) |
| [Exemption from fines](provisions/market-surveillance-fines.md) | Art 64(10) referred to "paragraphs 3 to 9" | Refers to paragraphs 2 to 9 — [corrigendum of 2 July 2025](../extracts/adopted/REG-2024-2847_corrigenda.md#corrigendum-2025-07-02) |

<a id="proposed-changes"></a>
## The CRA → proposed changes

| Provision | CRA now | Proposal |
|---|---|---|
| [Public procurement](provisions/transitional-procurement.md) | Article 5 | Deleted; the rule moves to the Public Procurement Act — [COM(2026) 590, Art 147(11)](../extracts/proposals/COM-2026-590_cra-art5-deletion.md#article-147-11) and [Art 68](../extracts/proposals/COM-2026-590_cra-art5-deletion.md#article-68) |
| [Medical devices](provisions/reporting-srp.md) | Outside the scope | Stay outside, but get reporting duties of their own. Commission: 30 days — [Art 87a](../extracts/proposals/COM-2025-1023_mdr-cyber-reporting.md#article-87a). Parliament: 24 hours — [Art 87a](../extracts/proposals/TA-10-2026-0433_mdr-cyber-reporting.md#article-87a) |

No proposal changes the start dates.
