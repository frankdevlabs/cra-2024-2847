# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is defined once in [`tracker.yaml`](tracker.yaml); identity values in the
> static docs are filled from it by `python3 bootstrap.py`. **Do not run it again**: it takes no
> options and overwrites `STATUS.md` with the empty template.

## What this repo is

A personal, open **legislative tracker** — not a software project. It follows one EU file:
**2022/0272 (COD)**, the *Cyber Resilience Act (CRA)*, adopted as **Regulation (EU) 2024/2847** (OJ 20 November 2024, in force
10 December 2024; proposal COM(2022) 454 final) and its implementation. Subject: cybersecurity requirements for products with digital
elements. (These facts come from [`tracker.yaml`](tracker.yaml).)

**Profile:** post-adoption. The status pages describe who applies the law, not who negotiated it. Implementation is in
[`docs/pipeline.md`](docs/pipeline.md) (Commission acts, guidance, standards, notified bodies) and
[`docs/netherlands.md`](docs/netherlands.md); the writing rules are in [`docs/reporting-standard.md`](docs/reporting-standard.md).

**Scope guard:** this repo tracks `2022/0272 (COD)` **only**. The authoritative scope is [`tracker.yaml`](tracker.yaml)
(`file_id` vs `keep_apart`). Keep these apart:

- `2025/0360 (COD)`, digital omnibus: own tracker. Only its link with the CRA reporting platform is noted here.
- `2026/0390 (COD)`, European Product Act: own tracker.
- `2026/0011 (COD)`, Cybersecurity Act 2: not tracked.
- `2026/0265 (COD)`, Public Procurement Act: **only** Article 147(11), which deletes Article 5 CRA, and its replacement, Article 68.
- `2025/0404 (COD)`, medical devices: **only** the reporting articles and safety requirements that use CRA terms.
- the Dutch Cyberbeveiligingswet (NIS2): a different bill from 36875, the Uitvoeringswet verordening cyberweerbaarheid, which **is** in
  scope.

"CRA" also stands for other things (credit rating agencies). Match on the full name or on 2024/2847.

There is no build, no app, no test suite. The "code" is Markdown + YAML + three Python skill drivers.

## Three-layer architecture (the big picture)

The repo deliberately separates three layers so links stay stable as the file evolves:

| Layer | Folder | What it is | Mutability |
|---|---|---|---|
| **Primary sources** | `sources/` | Register of every official document; PDFs/DOCX committed (incl. LIMITE — see `NOTICE` §2) | append-only |
| **Operative-text extracts** | `extracts/` | Diffable plain-text transcriptions of the operative articles, one set per version | versioned |
| **Analysis** | `docs/` | Human-readable analysis linking *down* into the two layers above | living |

`extracts/adopted/` holds the **text in force** (`REG-2024-2847`, from the Official Journal), its corrections, and the adopted act that
amends it (`REG-2025-327`): quote from here. Rules: [`CLAUDE.md`](extracts/adopted/CLAUDE.md). The slices are listed in
[`tracker.yaml`](tracker.yaml) (`extract_slices`).
`extracts/implementation/` holds the **delegated and implementing acts, the guidance and the standards decision**. Rules:
[`_TRANSCRIPTION_GUIDE.md`](extracts/implementation/_TRANSCRIPTION_GUIDE.md).
`extracts/prior-law/` holds the **older radio equipment rules** that end on 11 December 2027.
`extracts/proposals/` holds the parts of **pending proposals** that change or copy the CRA.
`extracts/transposition-nl/` holds the **Dutch bill** 36875 and the papers of the Eerste Kamer, in Dutch.
`extracts/council/` and `extracts/parliament/` hold only the transcription guides: the negotiation closed in 2024.

## Single sources of truth (don't hand-edit downstream copies)

- **`data/documents.yaml`** is the canonical document register. `sources/README.md` is its *rendered*
  table — edit the YAML, then update the table to match. Never edit the table alone.
- **`data/tracker-state.yaml`** is **auto-maintained by the daily tracker routine** (a scheduled remote
  agent that hashes watched source pages T1-*/T2-*/T3-*). The header says "Do not edit by hand" — respect it.
- **`data/positions.csv`** backs the institutional/provision comparison; keep it in sync with the
  `docs/provisions/*` and `docs/institutional-positions.md` prose.
- **`STATUS.md`** is the one-screen current snapshot (format spec: `docs/reporting-standard.md`);
  **`TIMELINE.md`** is the full sourced chronology. `STATUS.md`'s "What changed" table (headline subset) and
  its full counterpart **`docs/what-changed.md`** (every tracked provision, deep-linked to the operative
  extracts) are the authority on what the CRA changed and what later acts change in the CRA — consult them before
  you assert a rule.

## Adding a draft or final implementing measure (the live workflow)

When the Commission consults on, or adopts, a delegated or implementing act, guidance or a decision on standards, follow
[`extracts/implementation/_TRANSCRIPTION_GUIDE.md`](extracts/implementation/_TRANSCRIPTION_GUIDE.md): register the PDF, make the text
version with `commission_draft.py`, check it against the PDF, and link it from [`docs/pipeline.md`](docs/pipeline.md) and the provision
page. For a final text with a consulted draft in this repo, compare the two.

## Adding a Council compromise text (closed for this file)

The CRA was adopted in 2024, so no new compromise text is expected. If a Council text on a proposal that amends the CRA must be
transcribed, **use the `transcribe-council-extract` skill** and read `extracts/council/_TRANSCRIPTION_GUIDE.md` first.

Why this is non-trivial: the PDFs carry tracked changes (~~strikethrough~~ = deletion, **bold** = addition).
Plain `pdftotext`/`get_text()` **destroys that formatting** and merges old+new tokens (e.g. `9672 hours`
for "~~72~~ **96** hours"), silently producing *wrong legal text*. The skill's `pdf_changes.py` recovers
the markup from the PDF's structure; `render_pdf.py` page images are the cross-check (esp. for inline
single-number/short-word swaps, which `pdf_changes.py` can flip). Both must agree before committing.

Driver commands (run from repo root; `pip install pymupdf cffi` first — `cffi` is required):

```bash
# 1. Map every change (DELETED/NEW/AMENDED) before writing — the guardrail
python3 .claude/skills/transcribe-council-extract/pdf_changes.py "<source.pdf>" --all --mode summary
# 2. Extract consolidated + marked text to transcribe from
python3 .claude/skills/transcribe-council-extract/pdf_changes.py "<source.pdf>" --pages 2-16 --mode both
# 3. Visual cross-check (read the /tmp/*.png with the Read tool; start with the cover page)
python3 .claude/skills/transcribe-council-extract/render_pdf.py "<source.pdf>" --pages 1,18,19
# 4. Internal link + #anchor check (must end "0 broken") — mirrors the lychee CI
python3 .claude/skills/transcribe-council-extract/linkcheck.py .
```

Transcribe the **consolidated** result (changes applied, markup not reproduced), using the document's
**own** article/recital numbering (numbering shifts between versions — never copy a later version's numbers
onto an earlier text). Mark whole-provision deletions `[DELETED in ST <nnnn>/26]`, undecided source
brackets `[...]` preserved as-is, illegible passages `[illegible in source]`. Then branch
`extracts/st-<nnnn>-<yyyy>`, commit the file-set (not the `/tmp` PNGs), and PR to `main`.

## Adding an EP committee text (closed for this file)

Only two pending files matter: amendments to Article 147(11) or 68 of `2026/0265 (COD)`, and to Article 87a of `2025/0404 (COD)`. **Use
the `transcribe-parliament-extract` skill** and put the result in `extracts/proposals/`; rules live in
`extracts/parliament/_TRANSCRIPTION_GUIDE.md`.
Unlike Council texts there is no tracked-change redline to recover — transcribe the discrete amendments
as tabled (so `pdf_changes.py` does **not** apply). The **primary** read method is the **Read tool on
the committed PDF** (it renders the pages); `render_pdf.py` is an optional cross-check only if pymupdf is
available.

Two recurring traps:
- **Scope.** Check the interinstitutional reference on the cover page against `keep_apart` in `tracker.yaml`, and transcribe only the
  amendments to the articles named there.
- **doceo is WAF-blocked.** `www.europarl.europa.eu/doceo/...` returns HTTP 202 (AWS-WAF JS challenge)
  to all non-browser clients, for both `.pdf` and `.docx` — `curl`/WebFetch get 0 bytes. Confirm
  existence/metadata via the committee *documents* pages and OEIL, but obtain the operative text with the shared fetcher — `python3 $HOME/law-tracker/lib/fetch_blocked_doc.py "<doceo-url>" "sources/parliament/<DOC-ID>_<slug>_<date>.pdf"` (tiers curl-impersonate → headless Chromium and solves the AWS-WAF; setup in `~/law-tracker/lib/SETUP.md`) — commit it under `sources/parliament/`, then transcribe. If the fetcher fails, fall back to a manual browser download or a non-WAF mirror. If
  only metadata is confirmed, register metadata-only and set `pending_operative_text: true` — never
  assert per-provision content from a screenshot or a journalist's summary.

## Conventions

- **Relative links only** inside the repo — never `github.com/...` absolute URLs (they break on rename/fork/mirror).
- **Deep-link into `extracts/*.md#anchor`, not `sources/*.pdf#page`** — GitHub's PDF viewer can't anchor to a page.
- **Document naming:** `<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — stable number first, ISO
  date last, so chronological sort works (e.g. `REG-2024-2847_cyber-resilience-act_2024-10-23.pdf`).
- **Link checking (CI):** `lychee` runs on push/PR/weekly via `.github/workflows/link-check.yml`, configured
  by `lychee.toml`. Internal links are checked strictly; some external hosts (consilium register, EUR-Lex,
  Oeil, LinkedIn) are excluded because they bot-block or 404 for unreleased LIMITE docs.

## Disclaimer

Personal project, **not legal advice**, not any employer's view (`DISCLAIMER.md`). Original commentary is
CC BY 4.0 (`LICENSE`); EU documents and third-party works are not (`NOTICE`). Extracts are working
transcriptions — verify against the authoritative source before relying on them.
