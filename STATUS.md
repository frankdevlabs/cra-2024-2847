# Status snapshot — Cyber Resilience Act (Regulation (EU) 2024/2847)

| Field | Value |
|---|---|
| **Instruments** | **Cyber Resilience Act**, CRA (Reg (EU) [2024/2847](http://data.europa.eu/eli/reg/2024/2847/oj)), with six implementing measures. Procedure 2022/0272(COD) — [adopted text](extracts/adopted/CLAUDE.md) |
| **Status** | **Adopted and in force** since 10 December 2024. What still moves: standards, notified bodies, national law and changes through other acts |
| **Legal basis** | Article 114 TFEU |
| **Applies / transposes from** | Notified bodies **11 June 2026**; reporting **11 September 2026**; everything else **11 December 2027** |
| **Latest live workstream** | Implementation: **0 consultations open**, **6 texts final**, **0 of 41 standards cited**, **0 notified bodies** — [pipeline](docs/pipeline.md) · [what the act changed](docs/what-changed.md) |
| **As of** | **31 December 2026** (= `data/tracker-state.yaml` `last_run`) |

> Living snapshot — **not legal advice** ([`DISCLAIMER.md`](DISCLAIMER.md)). The act is sourced from the Official Journal, the pipeline from
> the Commission, CEN-CENELEC and NANDO, the Dutch bill from officielebekendmakingen.nl and the Eerste Kamer. Guidance is not binding.
> Extracts are working transcriptions — verify before relying on them.

## One-line status

The CRA is **in force** since **10 December 2024**. Makers must report exploited vulnerabilities and severe incidents since
**11 September 2026**; the product rules apply from **11 December 2027**. **No standard is cited** and **no notified body is listed**
yet, and the **Dutch implementing act** is still in the Eerste Kamer. History: [`TIMELINE.md`](TIMELINE.md).

## Where each institution stands

<!-- Post-adoption profile: Commission (delegated and implementing acts, guidance, standardisation request), ENISA (reporting platform),
     Netherlands (implementing act, supervisor, national desk). The co-legislators finished on 23 October 2024 and have no block here.
     Format: docs/reporting-standard.md. Replace fields, do not append to them. -->

### European Commission — adopts delegated and implementing acts, guidance and the request for standards
- **Stage:** **Six texts are final**; no consultation is open and no draft is awaited — [pipeline](docs/pipeline.md#where-it-stands).
- **Latest act:** **New deadlines for the 41 standards**, Implementing Decision C(2026) 7861 (10 November 2026) — [text](extracts/implementation/ID-2026-7861_standardisation-deadlines-art27_final.md#article-1) · [source](https://ec.europa.eu/transparency/documents-register/api/files/C%282026%297861_0/de00000001090398). The [guidance](extracts/implementation/GL-2026-6013_guidance-art26_final.md#section-1) is in the Official Journal since 17 November 2026.
- **Owner:** DG CNECT.
- **Position:** The start dates stand; it has **not proposed to postpone** the act, although industry asks for it — [fault lines](docs/fault-lines.md#stop-the-clock).
- **Next:** Delegated act on EU cybersecurity certificates as proof of conformity ([Article 27(9)](extracts/adopted/REG-2024-2847_conformity-art27-34.md#article-27-9)); planned for Q4 2026, not published.

### ENISA — runs the single reporting platform
- **Stage:** **Platform live**; makers report there — [portal](https://portal.cra-srp.enisa.europa.eu/) · [page](docs/provisions/reporting-srp.md).
- **Latest act:** Platform [upgraded to version 1.6](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp) (15 December 2026; what changed not yet documented), after the [launch](https://www.enisa.europa.eu/news/the-cra-single-reporting-platform-is-launched) on 11 September 2026.
- **Owner:** ENISA, with the national CSIRTs designated as coordinator.
- **Position:** Open-source stewards report from **11 December 2027**, not earlier — [open source](docs/provisions/open-source.md).
- **Next:** First trend report, within 24 months of the start of the reporting duty ([Article 17(3)](extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-17-3)).

### Netherlands — implementing act, supervisor and national desk
- **Stage:** Bill 36875 is **in the Eerste Kamer**; adopted by the Tweede Kamer on 10 September 2026. The RDI **has no CRA powers yet** — [page](docs/netherlands.md).
- **Latest act:** Answers to the Eerste Kamer, 36875 C (14 December 2026) — [text](extracts/transposition-nl/KST-36875-C_nota-naar-aanleiding-van-het-verslag.md) · [source](https://zoek.officielebekendmakingen.nl/kst-1287006.html).
- **Owner:** State Secretary Aerdts (Economic Affairs and Climate). RDI supervises, NCSC receives the reports.
- **Position:** The bill is workable and needs no new feasibility test; the desk is evaluated after half a year ([question 1](extracts/transposition-nl/KST-36875-C_nota-naar-aanleiding-van-het-verslag.md#vraag-1)).
- **Next:** The committees discuss the procedure on **12 January 2027**. No date for the vote or the entry into force.

### Advisory bodies & Member States

| Body | Latest act (date) | Position |
|---|---|---|
| **EESC** | [Opinion CES4103/2022](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52022AE4103) (14 December 2022) | Welcomed the act; wanted guidelines and resources for ENISA — [positions](docs/institutional-positions.md) |
| **EDPS** | [Opinion](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52022XX1129(01)) (9 November 2022) | Supported it; wanted data protection by design among the requirements |
| **Germany** | [Implementing act](https://www.recht.bund.de/bgbl/1/2026/355/VO.html) (published 25 November 2026) | The BSI is supervisor and notifying authority |
| **Other Member States** | — | Not tracked per country |

## Next milestones to watch

- [ ] **12 January 2027** — Eerste Kamer: committees decide on the further handling of bill 36875 — [Netherlands](docs/netherlands.md#where-it-stands)
- [ ] **18 January 2027** — CEN: planned ratification of EN 40000-1-3 on vulnerability handling — [standards](docs/pipeline.md#standards)
- [ ] **31 January 2027** — Deadline for the 26 product-specific standards — [standards](docs/pipeline.md#standards)
- [ ] **24 February 2027** — CEN: planned availability of EN 40000-1-3 — [standards](docs/pipeline.md#standards)
- [ ] **26 March 2027** — Health record systems get their own technical file and assessment — [text](extracts/adopted/REG-2025-327_cra-amendments-art104.md#article-105)
- [ ] **6 April 2027** — Parliament: amendments to the Public Procurement Act, which would delete Article 5 — [transition](docs/provisions/transitional-procurement.md)
- [ ] **30 October 2027** — Deadline for the other 13 general standards — [standards](docs/pipeline.md#standards)
- [ ] **11 December 2027** — **The CRA applies in full**; the radio equipment rules end — [transition](docs/provisions/transitional-procurement.md)
- [ ] **11 June 2028** — Older EU type-examination certificates stop being valid ([Article 69(1)](extracts/adopted/REG-2024-2847_final-provisions-art66-71.md#article-69-1)) — [transition](docs/provisions/transitional-procurement.md)
- [ ] **11 September 2028** — Commission report on the reporting platform ([Article 70(2)](extracts/adopted/REG-2024-2847_final-provisions-art66-71.md#article-70-2)) — [pipeline](docs/pipeline.md#planned)
- [ ] **11 December 2030** — First evaluation of the act ([Article 70(1)](extracts/adopted/REG-2024-2847_final-provisions-art66-71.md#article-70-1)) — [pipeline](docs/pipeline.md#planned)

No date: the first standard cited in the Official Journal, the first notified body, the delegated act on certificates and the Dutch act.

Resolved milestones are in [`TIMELINE.md`](TIMELINE.md); tracker findings are in [`docs/triage/`](docs/triage/).

## What changed in the latest text vs earlier reporting

**Law before the CRA → adopted act** (headline rows):

| Provision | Current law | Adopted act |
|---|---|---|
| [Scope](docs/provisions/scope-exclusions.md) | Cybersecurity rules only for [internet-connected radio equipment](extracts/prior-law/DR-2022-30_radio-equipment-cybersecurity.md#article-1) | All hardware and software with a data connection, unless excluded — [Art 2(1)](extracts/adopted/REG-2024-2847_general-provisions-art1-5.md#article-2-1) |
| [Product requirements](docs/provisions/essential-requirements.md) | Radio equipment: protect the network, personal data and against fraud | 13 requirements for every product, based on a risk assessment — [Annex I, Part I](extracts/adopted/REG-2024-2847_essential-requirements-annex1-2.md#annex-i-part-i) |
| [Security updates](docs/provisions/essential-requirements.md) | No fixed period | Support period of at least five years, or shorter if the product is used for less time — [Art 13(8)](extracts/adopted/REG-2024-2847_manufacturers-art13.md#article-13-8) |
| [Reporting](docs/provisions/reporting-srp.md) | NIS2: significant incidents of **organisations** | Exploited vulnerabilities and severe incidents of **products**: 24 hours, 72 hours, final report — [Art 14](extracts/adopted/REG-2024-2847_reporting-art14-17.md#article-14) |
| [Conformity assessment](docs/provisions/conformity-standards.md) | Radio equipment only | Self-assessment, or a notified body for important and critical products — [Art 32](extracts/adopted/REG-2024-2847_conformity-art27-34.md#article-32) |
| [Fines](docs/provisions/market-surveillance-fines.md) | None at EU level | Up to EUR 15 million or 2.5% of turnover — [Art 64](extracts/adopted/REG-2024-2847_delegation-penalties-art61-65.md#article-64) |

**The CRA → adopted or proposed change** (headline rows):

| Provision | CRA | Change |
|---|---|---|
| [Health record systems](docs/provisions/manufacturer-obligations.md) | The CRA's own technical file and assessment procedure | **Adopted:** follow the health data rules from 26 March 2027 — [Art 104](extracts/adopted/REG-2025-327_cra-amendments-art104.md#article-104) |
| [Public procurement](docs/provisions/transitional-procurement.md) | Article 5 | **Proposed:** deleted; the rule moves to the Public Procurement Act — [Art 147(11)](extracts/proposals/COM-2026-590_cra-art5-deletion.md#article-147-11) |

**Full diff** (every tracked provision, with deep links): [`docs/what-changed.md`](docs/what-changed.md).
