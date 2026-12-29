# Transcription guide — implementing measures

Rules for the text versions in this folder: delegated and implementing acts, guidance and decisions on standards under the Cyber
Resilience Act. The text must be exact, so that a later version can be compared with it.

## Which documents

- **Transcribe** every draft that is put out for consultation from now on, and every adopted act or guidance.
- **Not transcribed:** the consulted drafts of measures that were already final when this folder was made (December 2026), and the
  questions and answers of the Commission. The latter stay as PDF; see [the pipeline](../../docs/pipeline.md#final).
- **The text of the act itself** belongs in [`../adopted/`](../adopted/), not here.

## File names

`<TYPE>-<year>-<number>_<topic>[-art<NN>]_final.md`, or `<TYPE>-<topic>-art<NN>_draft.md` while there is no number.

| Type | Meaning |
|---|---|
| `DR` | Delegated regulation |
| `IR` | Implementing regulation |
| `ID` | Implementing decision |
| `GL` | Guidance |

The date is in the header. Split a long document by its own parts or chapters and
keep the same split for the final text.

## Making a text version

The PDFs are clean: they have no tracked changes. `pdf_changes.py` is therefore not needed. Use `commission_draft.py`
(`pip install pymupdf`), from the root of the repo:

```bash
python3 .claude/skills/transcribe-council-extract/commission_draft.py "<source.pdf>" > /tmp/out.md
python3 .claude/skills/transcribe-council-extract/commission_draft.py "<source.pdf>" --pages 2-34 --prefix sec > /tmp/out.md
```

1. The script writes one source paragraph per line, footnotes as `[^n]`, and an anchor per section, paragraph, recital or article.
2. It names the pages with a table on stderr. Set those tables, and forms with columns or tick boxes, by hand and check them against the
   rendered page.
3. Add the header: title, status, legal basis, dates, link to the PDF and links to the analysis.
4. Check completeness: compare every line of `pdftotext -layout "<source.pdf>" -` with the result, and check that the paragraph
   numbers and footnotes run on without a gap.
5. Run `linkcheck.py`. It must end with "0 broken".

## Faithfulness

- Copy the text word for word, with the document's **own** numbering, placeholders and brackets.
- **Keep errors in the source.** Do not correct them; a silent correction shows up later as a change.
- Leave out only page headers, page numbers, line breaks and the table of contents.
- Put a remark of our own in square brackets or in a line marked "Transcription note". `[empty in source]` marks a footnote
  without text.

## Comparing draft and final

```bash
git diff --no-index --word-diff extracts/implementation/<name>_draft.md extracts/implementation/<name>_final.md
```

Put what changed in a table **consulted draft → final text** in [`docs/what-changed.md`](../../docs/what-changed.md), with a link to the
paragraph, and the headline row in [`STATUS.md`](../../STATUS.md).
