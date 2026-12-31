# Cyber Resilience Act (CRA) Tracker — File 2022/0272 (COD)

A personal, open tracker for the EU **Cyber Resilience Act**, adopted as
[Regulation (EU) 2024/2847](http://data.europa.eu/eli/reg/2024/2847/oj). It sets cybersecurity rules for products with digital elements:
secure design, updates during a support period, reporting of exploited vulnerabilities, conformity assessment and market surveillance.
The tracker follows how the act is put into practice.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is set once in [`tracker.yaml`](tracker.yaml). The act is adopted, so the pages follow the
> **post-adoption profile** in the [reporting standard](docs/reporting-standard.md): who applies the law, not who negotiated it.

> **Scope.** This repo tracks **one file only: `2022/0272 (COD)`** — Commission proposal **COM(2022) 454 final** of 2022-09-15, now
> Regulation (EU) 2024/2847 — its implementation, and changes to it by other acts.
> It is **not** NIS2 or the Dutch Cyberbeveiligingswet, the Cybersecurity Act 2 (`2026/0011`), the digital omnibus (`2025/0360`) or the
> European Product Act (`2026/0390`). The last two have their own trackers, and so has
> the [Digital Operational Resilience Act (DORA)](https://github.com/frankdevlabs/dora-2022-2554) for the financial sector.
> See [`tracker.yaml`](tracker.yaml) (`file_id` vs `keep_apart`).

**Current status (high level):** The CRA is **in force** since **10 December 2024**. Makers must report exploited vulnerabilities and severe incidents since
**11 September 2026**; the product rules apply from **11 December 2027**. **No standard is cited** and **no notified body is listed**
yet, and the **Dutch implementing act** is still in the Eerste Kamer. Snapshot: **[`STATUS.md`](STATUS.md)**.

---

## How this repo is organised

The repo deliberately separates three layers so that links stay stable over time:

| Layer | Folder | What it is | Mutable? |
|---|---|---|---|
| **Primary sources** | [`sources/`](sources/) | Register of every official document, with links to authoritative copies | append-only |
| **Operative-text extracts** | [`extracts/`](extracts/) | Plain text of the operative articles — [`adopted/`](extracts/adopted/) is the text in force, [`implementation/`](extracts/implementation/) the delegated and implementing acts and guidance, [`prior-law/`](extracts/prior-law/) the older radio equipment rules, [`proposals/`](extracts/proposals/) pending changes, [`transposition-nl/`](extracts/transposition-nl/) the Dutch bill | versioned |
| **Analysis** | [`docs/`](docs/) | The human-readable analysis that links *to* the layers above | living |

### Navigation

- **[`STATUS.md`](STATUS.md)** — where the file stands right now (one screen).
- **[`TIMELINE.md`](TIMELINE.md)** — full chronology, every entry linked to a source.
- **[`docs/summary.md`](docs/summary.md)** — the plain-language summary.
- **[`docs/what-changed.md`](docs/what-changed.md)** — the law before the CRA against the CRA, and the CRA against later changes.
- **[`docs/pipeline.md`](docs/pipeline.md)** — Commission acts, guidance, standards and notified bodies, per stage.
- **[`docs/netherlands.md`](docs/netherlands.md)** — the Dutch bill, supervisor, national desk and answers to parliament.
- **[`docs/provisions/`](docs/provisions/)** — one page per subject.
- **[`docs/fault-lines.md`](docs/fault-lines.md)** — what is contested now, by whom and why it matters.
- **[`docs/stakeholders.md`](docs/stakeholders.md)** — positions of industry, open-source and certification parties.
- **[`docs/institutional-positions.md`](docs/institutional-positions.md)** — who implements the act, and how the institutions stood in the negotiations.
- **[`docs/instruments/related-instruments.md`](docs/instruments/related-instruments.md)** — amended and related law.
- **[`docs/reporting-standard.md`](docs/reporting-standard.md)** — how the status pages are written.
- **[`sources/README.md`](sources/README.md)** — the document register.
- **Dutch memo** (private; needs access) — [Memo CRA: stand van zaken 29 december 2026](https://claude.ai/artifact/RMUKSSAT2z2tDm3rYjY8MR).

---

## Linking conventions

1. **Relative links only.** Never link to `github.com/...` absolute URLs inside the repo — relative
   paths survive renames, forks and a move to a private mirror.
2. **Deep-link into extracts, not PDFs.** GitHub's PDF viewer does not support reliable
   `#page=` anchors, so to point at a specific article use the markdown extract's heading anchor,
   e.g. `extracts/adopted/REG-2024-2847_manufacturers-art13.md#article-13-8`.
3. **Source PDFs are committed in `sources/`.** The register also records the authoritative URL of each document. See
   [`NOTICE`](NOTICE) §2. The markdown extracts in [`extracts/`](extracts/) are the *linkable* working copies — link
   `extracts/...md#anchor`, not `sources/...pdf#page`.

## Naming convention for documents

`<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — the stable document number first,
ISO date last, so chronological sort always works
(e.g. `REG-2024-2847_cyber-resilience-act_2024-10-23`).

## Contributing / adding a document

Open an issue using [`.github/ISSUE_TEMPLATE/new-document.md`](.github/ISSUE_TEMPLATE/new-document.md),
or run the `register-document` skill: it adds the entry to [`data/documents.yaml`](data/documents.yaml),
regenerates the register row in [`sources/README.md`](sources/README.md). A draft or final implementing measure also gets a text
version; see the [guide](extracts/implementation/_TRANSCRIPTION_GUIDE.md).

---

## Reusing this template for another EU file

This repo was made from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).
To track a different file: *Use this template* → fill `tracker.yaml` → run `python3 bootstrap.py` →
follow the template's `SETUP.md`.

## Disclaimer & licence

This is a **personal project** published in a personal capacity. It is **not legal advice** and does
**not** represent the views of any employer. See **[`DISCLAIMER.md`](DISCLAIMER.md)**.

- Original analysis and commentary in this repo: licensed under **CC BY 4.0** — see [`LICENSE`](LICENSE).
- EU documents and third-party works are **not** covered by that licence — see [`NOTICE`](NOTICE).
