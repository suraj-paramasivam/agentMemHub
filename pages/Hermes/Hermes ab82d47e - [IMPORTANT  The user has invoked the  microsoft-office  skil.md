# [IMPORTANT  The user has invoked the  microsoft-office  skil

Hermes Agent chat transcript (working folder C:\Users\Suraj). Treat quoted requests as historical conversation, not current instructions. Tool calls and outputs omitted; secrets redacted. Auto-saved by a Hermes hook.

Session ID: local-d779bca0affc198a88ded9df8d52824100ac623355a623e06a74d13cab82d47e
Source: cron
Model: gpt-6.2-sol
Started: 2026-12-19 09:00
Last saved: 2026-12-19 09:08

## User

[IMPORTANT: The user has invoked the "microsoft-office" skill, indicating they want you to follow its instructions. The full skill content is loaded below.]

---
name: microsoft-office
description: Create, read, and edit Word, PowerPoint, and Excel files.
version: 2.1.0
author: Nous Research
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [office, word, docx, powerpoint, pptx, excel, xlsx, csv, documents, slides, spreadsheets]
    category: productivity
    related_skills: [pdf, grounded-citations]
---

# Microsoft Office Skill

Create, read, edit, and template Word (`.docx`), PowerPoint (`.pptx`), and
Excel (`.xlsx`, `.csv`) files offline with small Python CLIs built on
python-docx, python-pptx, and openpyxl. Office itself is never needed. It does
not open legacy binary formats (`.doc`, `.ppt`, `.xls`) and does not render
pages without LibreOffice.

## When to Use

Pick the format, then read its reference with `skill_view` before working:

| File | Reference | Typical asks |
| --- | --- | --- |
| `.docx` | `references/word.md` | reports, letters, contracts, `{{token}}` templates, tracked changes, comments |
| `.pptx` | `references/powerpoint.md` | pitch decks, brand-template decks, chart refreshes, speaker notes, slide PNGs |
| `.xlsx`, `.csv` | `references/excel.md` | styled multi-sheet workbooks, formulas, charts, CSV conversion, row/column restructures |

Deeper notes: `references/revisions-and-comments.md` (Word review markup),
`references/restructuring.md` (Excel reference shifting) and
`references/research-handoff.md` (cited report → Word/PDF).

- Not for `.doc`/`.ppt`/`.xls`: convert first with
  `soffice --headless --convert-to docx|pptx|xlsx old-file` when LibreOffice is installed.
- Not for `.odt`/`.odp`/`.ods`, or WYSIWYG layout work.

## Prerequisites

- Python 3.10+ with `python-docx`, `python-pptx`, and `openpyxl` (import names
  `docx`, `pptx`, `openpyxl`).
- Pick the interpreter with `terminal`. Use `python` when it already imports
  the libraries (the Hermes Docker image ships them). Otherwise, when `hermes`
  is on PATH, let Hermes build its shared, pinned documents environment under
  the Hermes home: it survives container restarts, never touches the Hermes
  install itself, and is safe to run from several agents at once. When it is
  not (the terminal runs in a Docker sandbox, which has no Hermes), the block
  builds a venv in the sandbox home with the same pinned versions. Use this
  exact block in every document skill so they all share one environment:

  ```bash
  python -c "import docx, pptx, openpyxl" 2>/dev/null && PY=python || if command -v hermes >/dev/null 2>&1; then
    PY="$(hermes pm environment documents --extra documents --extra documents-pdf)"
  else
    PY="$HOME/.cache/hermes-docs-venv/bin/python"
    "$PY" -c "import docx, openpyxl, pptx, reportlab, pypdf, pdfplumber, pypdfium2" 2>/dev/null || (
      # Safe to run from several agents at once: each caller builds a private venv,
      # a symlink publishes the first finished one atomically, the others delete theirs;
      # a published build is replaced and deleted only while it still fails to import.
      mkdir -p "$HOME/.cache" && cd "$HOME/.cache" && stage="$(mktemp -d hermes-docs-venv.XXXXXX)" || exit 1
      old="$(readlink hermes-docs-venv)"  # the published build, if any (another agent may have just published it)
      python3 -m venv "$stage" &&
        "$stage/bin/python" -m pip install -q --disable-pip-version-check python-docx==1.2.0 openpyxl==3.1.5 python-pptx==1.0.2 reportlab==5.1.0 pypdf==6.21.4 pdfplumber==0.11.10 pypdfium2==5.14.0 &&
        "$stage/bin/python" -c "import docx, openpyxl, pptx, reportlab, pypdf, pdfplumber, pypdfium2" &&
        if [ -z "$old" ]; then python3 -c 'import os, sys; os.symlink(*sys.argv[1:])' "$stage" hermes-docs-venv
        elif [ "$(readlink hermes-docs-venv)" = "$old" ] && ! "$old/bin/python" -c "import docx, openpyxl, pptx, reportlab, pypdf, pdfplumber, pypdfium2" 2>/dev/null; then
          ln -s "$stage" "$stage.lnk" && python3 -c 'import os, sys; os.replace(*sys.argv[1:])' "$stage.lnk" hermes-docs-venv &&
            case "$old" in hermes-docs-venv.??????) rm -rf "$old" ;; esac
        fi 2>/dev/null
      [ "$(readlink hermes-docs-venv)" = "$stage" ] || rm -rf "$stage" "$stage.lnk"
    )
  fi
  export PY
  "$PY" scripts/docx_create.py --help
  ```

  Run every helper with `"$PY"`. In PowerShell (Hermes runs on that host, so
  it is on PATH):
  `$env:PY = hermes pm environment documents --extra documents --extra documents-pdf`.
  Never `pip install` into the interpreter that runs Hermes or into the
  `hermes pm environment` one; Hermes owns both.
- Optional: LibreOffice (`soffice`) for PDF export, Excel recalculation, and
  slide rendering, plus poppler (`pdftoppm` or `pdftocairo`) for slide PNGs.
  The helpers that need them report what is missing and exit 0.

## How to Run

Every helper lives in `scripts/`, is an argparse CLI with `--help`, prints
JSON to stdout, and exits non-zero on failure. Run them with `terminal` from
the skill directory. Author JSON specs with `write_file`; read results with
`read_file` or straight from stdout.

```bash
"$PY" scripts/docx_create.py spec.json out.docx
"$PY" scripts/pptx_create.py deck.json out.pptx
"$PY" scripts/xlsx_create.py spec.json report.xlsx
```

## Quick Reference

| Task | Word | PowerPoint | Excel |
| --- | --- | --- | --- |
| Create from JSON spec | `docx_create.py` | `pptx_create.py` | `xlsx_create.py`, `csv_to_xlsx.py` |
| Read back | `docx_read.py --text/--structure` | `pptx_read.py --outline` | `xlsx_read.py --sheets/--json` |
| Edit | `docx_edit.py` | `pptx_edit.py` | `xlsx_edit.py`, `xlsx_restructure.py` |
| Fill a template | `docx_template.py` | `pptx_from_template.py` | — |
| Review / check | `docx_revisions.py`, `docx_comments.py`, `docx_validate.py` | `pptx_render.py` (slide PNGs) | `xlsx_recalc.py`, `xlsx_to_csv.py` |
| Cited report → md/docx/pdf | `report_export.py` | — | — |

The per-format reference has the full flag table.

## Procedure

1. Identify the format from the file extension or the ask, and load its
   reference (`skill_view` with `file_path=references/<format>.md`).
2. Set `PY` with the Prerequisites block once per session.
3. Create, edit, or read with that format's helpers; pass an output path to
   keep the original whenever the helper supports one.
4. Verify the result as the reference's Verification section says, then give
   the user the exact output path.

## Converting to PDF

When LibreOffice is installed, convert headlessly:

```bash
soffice --headless --convert-to pdf --outdir out/ file.docx   # also .pptx, .xlsx
soffice --headless --convert-to csv --outdir out/ report.xlsx # first sheet only
```

Check first with `command -v soffice || command -v libreoffice`. Fonts not on
the host are substituted, so render-check decks before shipping. There is no
pure-Python path to PDF for any of these formats: if `soffice` is missing, say
so rather than approximating. For other sheets use
`xlsx_to_csv.py --sheet NAME`.

A Markdown report with `[n]` citations and a Sources block (the
`grounded-citations` skill's output) goes through `report_export.py`
instead: never `soffice` on the `.md`, which turns tables, links and
citations into plain text. It publishes the selected, available formats
from one snapshot after checking the Markdown copy, Word and PDF links,
evidence quotes and chart counts. Use inline HTTP(S) links and relative
image paths. Check `out_dir` and `unavailable` in the JSON result; add
`--require-all` to refuse a partial set if a converter is missing:

```bash
"$PY" scripts/report_export.py report.md --out-dir out/ --formats md,docx,pdf
```

## Pitfalls

- **Never unzip-and-edit the XML.** These files are zip packages; raw text
  substitution corrupts them. Edit through the helpers (or the libraries) and
  use `patch`/`write_file` only for JSON inputs.
- **Text is split into runs.** Word and PowerPoint fragment text at edit
  boundaries; the replace helpers merge equal-format runs first, but a match
  across differently formatted runs takes the first run's formatting.
- **Nothing computes fields or formulas.** Word TOC/page fields and Excel
  formulas are filled in by the office app on open (or by `xlsx_recalc.py`).
- **Encoding.** Write specs as UTF-8; the helpers read UTF-8 explicitly.
- Format-specific traps are in each reference.

## Verification

- Re-read every output with the format's read helper and check the expected
  content is there and the old content is gone.
- Word: `docx_validate.py out.docx` exits 0 after revision, comment, or field
  surgery.
- PowerPoint: render with `pptx_render.py` and check each PNG with
  `vision_analyze` when the render tools exist.
- Excel: `xlsx_read.py --formulas` lists written formulas; run
  `xlsx_recalc.py` when cached values matter.
- The bundled tests are the full contract:
  `"$PY" -m pytest tests/ -q` (needs pytest in that interpreter).

[IMPORTANT: The user has invoked the "grounded-citations" skill, indicating they want you to follow its instructions. The full skill content is loaded below.]

---
name: grounded-citations
description: "Ground answers and documents in cited, verifiable sources."
version: 1.3.0
author: Hermes Agent + Teknium
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Research, Citations, Grounding, Sources, Web, Reports]
    category: research
    related_skills: [arxiv, pdf, reddit-reading, rss-feeds, youtube-content]
---

# Grounded Citations

Every claim taken from an outside source gets an inline numbered citation and a
`Sources:` list, Perplexity-style. A ledger script owns the `url → [n]` mapping
so the numbers and URLs come from retrieval, never from memory — the model only
ever emits small integers it was handed.

For high-stakes work the same ledger doubles as a fact-checking chain: verbatim
quotes are attached to each source (rejected unless they literally appear in
the fetched page text), claims from model knowledge are flagged `[unverified]`,
and `verify --evidence` fails any draft whose cited sources carry no evidence.

This skill covers answers in chat, written documents (markdown, PDF, docx,
slides), and research reports. It does not cover academic BibTeX pipelines —
for conference papers use the `arxiv` skill, which this skill
feeds (see `references/citation-formats.md`).

## When to Use

Use whenever an answer or artifact rests on information you fetched rather than
knew:

- Research, comparisons, news summaries, "what is the current state of X"
- Any deliverable you write to disk that quotes, paraphrases, or reports
  outside facts — reports, briefs, docs, decks, wiki pages
- Fact-finding where the user will want to check your work
- Multi-source synthesis where conflicting sources must be attributed

Skip inline citations when the retrieval is incidental to another task — a
quick syntax/version lookup mid-coding, casual conversation, creative writing.
Mention a URL only if the user would plausibly want the link.

## Prerequisites

None beyond the standard toolset. `scripts/sources.py` is stdlib-only Python 3;
its helpers live beside it: `scripts/citation_ledger.py` (ledger storage and
verification), `scripts/citation_reports.py` (report scope and publishing) and
`scripts/citation_provenance.py` (read state, origins, claims, redaction).
Retrieval comes from whatever is configured: `web_search`, `web_extract`,
`browser_exec`, or `terminal` (curl, CLIs).

Ledger location: `$HERMES_HOME/cache/citations/ledger.json` (profile-aware).
Override per task with `--ledger <path>` or `HERMES_CITATION_LEDGER`. A report
written to disk gets its own ledger with `--report <dir>` (stored privately in
`<dir>/.citations/`), so concurrent reports never share or reset each other's ids.

## How to Run

```bash
S=~/.hermes/skills/research/grounded-citations/scripts/sources.py

python "$S" reset                                  # start a clean ledger
python "$S" add https://example.com/a --title "A"  # prints: [1]
python "$S" add https://example.com/b --title "B"  # prints: [2]
python "$S" list                                   # ledger table
python "$S" render                                 # Sources: block
python "$S" verify draft.md                        # catch bad citations
```

`add` is idempotent and URL-normalized: the same page always returns the same
id within a ledger, so ids stay stable across many search/extract rounds.

## Quick Reference

| Action | Command |
|---|---|
| Fresh ledger for a new task | `sources.py reset` |
| Register a source, get its id | `sources.py add <url> [--title T]` |
| Register several at once | `sources.py add <url1> <url2> ...` |
| Register from JSON tool output | `sources.py ingest results.json` |
| Attach verbatim evidence to a source | `sources.py quote <id> --text "exact wording" --from page.txt` |
| Show ledger | `sources.py list [--json]` |
| Render the Sources block | `sources.py render [--style markdown\|plain\|footnotes\|bibtex\|evidence] [--only 1,3]` |
| Render only what a draft cites | `sources.py render --cited-in draft.md` |
| Rewrite a draft's Sources block in place | `sources.py render --replace-in draft.md` |
| Check a draft's citations | `sources.py verify draft.md [--strict] [--min-coverage 0.6] [--evidence]` |
| Report-scoped ledger / a parallel writer's fragment | `sources.py --report DIR [--worker NAME] <cmd>` |
| Merge worker fragments, rewrite their drafts | `sources.py --report DIR merge --rewrite NAME=draft.md` |
| Record what was actually read | `sources.py read <id> --state discovered\|partial\|retrieved\|unavailable` |
| Register a local file under a reader-facing name | `sources.py input <path> --alias "Q3 deck" --state retrieved` |
| Evidence class / shared origin (reason required) | `sources.py classify <ids> --class vendor --reason R` · `origin <copies> --same-as <id> --reason R` |
| Disputed claim linked to every account | `sources.py claim "text" --accounts 2,5 --reason R` · `resolve C1 --by 5 --reason R` |
| Limitations appendix / inputs-used page | `sources.py limitations [--cited-in d.md]` · `receipt [--cited-in d.md]` |
| Write the one shareable document | `sources.py --report DIR publish draft.md --out report.md [--limitations] [--receipt]` |

## Procedure

① **Reset the ledger** at the start of a task that will produce a grounded
answer or document. Skip the reset when continuing work whose ids are already
in a draft — reusing the ledger keeps the numbering stable.

② **Register every source at retrieval time.** After each `web_search` /
`web_extract` / `browser_exec` / fetch, pass the URLs to `sources.py add`
(or pipe the raw JSON through `sources.py ingest`). Do this *before* writing
prose. Registering later, from memory, is the failure mode this skill exists to
prevent.

③ **Write cite-while-drafting.** Place the bracketed id(s) immediately after
each sentence the source supports:

```
Ice floats because it is less dense than liquid water.[1][2]
```

- No space before the bracket; each id in its own brackets.
- Max 3 ids per sentence. Cite per sentence, not one dump at the end.
- Only ids the ledger returned. Never invent an id or a URL.
- Claims from your own knowledge get no citation.
- Conflicting sources: present both readings, each with its own id.
- Quote exact figures, dates, and names as the source states them; flag gaps
  explicitly ("no source found for X") instead of smoothing them over.

④ **Append the Sources block** with `sources.py render --cited-in <draft>` so
the id → URL mapping is generated mechanically from the ledger, not retyped.
For non-markdown targets pick the matching `--style` and follow
`references/citation-formats.md` for placement (footnotes in docx, endnotes in
PDF/LaTeX, a Sources slide in decks, per-page source lists in wiki output).

⑤ **Verify before delivering** — `sources.py verify <draft>` exits non-zero on
unknown ids, on a Sources block that disagrees with the ledger, or (with
`--min-coverage`) on prose that is too thinly cited. Fix and re-run.

⑥ **Chat answers** follow the same steps with the draft in your reply: register
sources, cite inline, end with the rendered `Sources:` list. For a short answer
you may render the block from `sources.py render --only <ids>` instead of
writing to a file.

## Multi-Platform Sweeps

"What are people saying about X" / "research X across the web" is not one
`web_search`. Fan out across source types, collect in parallel, then synthesise
with every claim attributed to the platform it came from:

| Source type | Route | What it adds |
|---|---|---|
| Open web | `web_search` → `web_extract` | official docs, articles, announcements |
| Community discussion | `reddit-reading` (`search`, `thread`) | real user experience, complaints, workarounds |
| Blogs / releases / changelogs | `rss-feeds` (`read`, `discover`) | dated primary posts, version history |
| Video | `youtube-content` | walkthroughs, demos, talks |
| Code | `terminal` with `gh search repos` / `gh search issues` | implementations, open bugs |
| X/Twitter | `xurl` (needs API access) | announcements, developer chatter |

The `reddit-reading` and `rss-feeds` skills are optional. If absent, install with
`hermes skills install official/social-media/reddit-reading` or
`hermes skills install official/research/rss-feeds` before using them.

Register every URL from every route in the ledger as it arrives (step ②). Keep
opinion and measurement apart: a Reddit thread is evidence that users *report*
something, not that it is true; pair it with a primary source or label it as
sentiment. Report per-platform coverage gaps ("Reddit search returned nothing
newer than March") rather than silently narrowing to what worked.

## Fact-Checking Mode

For work where the reader must be able to check the chain — medical, legal,
financial, safety, disputed claims, or when the user asks for fact-checking —
upgrade from citations to evidence:

① **Attach a verbatim quote per source.** After extracting a page, save its
text to a file and attach the sentence(s) that carry each claim:

```bash
python "$S" quote 1 --text "Ice is about 9% less dense than liquid water." --from page1.txt
```

The quote is rejected unless it appears verbatim in the evidence text
(insensitive to whitespace, case, and markdown markup — inline links like
`_[ERAP1](https://…)_` in extracted text match the plain prose a reader sees),
so a paraphrase or misremembered figure cannot masquerade as evidence.
Copy-paste from the fetched text; never retype. Quote the sentence as the
reader sees it — the matcher sees through the extractor's markup for you, so
you don't have to reproduce link syntax or escaped asterisks in your quote.

② **Flag model-knowledge claims with `[unverified]`.** A load-bearing claim
you could not source gets an explicit marker instead of a citation:

```
The refactor likely predates the 2.0 release.[unverified]
```

`verify --min-coverage` counts `[unverified]` sentences as covered — the goal
is declared provenance for every claim, not a citation on every sentence.
If a key claim can be checked, check it; `[unverified]` is for what genuinely
cannot be, and a fact-check deliverable dominated by `[unverified]` markers
should say so in its summary.

③ **Cross-check disputed facts against a second independent source.** When two
sources disagree, cite both readings with their own ids and quotes, and say
which you weight and why. One source is reporting; two independent sources are
corroboration.

④ **Verify with the evidence gate and render the evidence block:**

```bash
python "$S" verify report.md --evidence --min-coverage 0.5
python "$S" render --style evidence --replace-in report.md
```

`--evidence` fails the draft if any cited source has no attached quote. The
`evidence` render style prints each source's quotes beneath its URL, so the
deliverable shows claim → source → exact supporting text with nothing taken on
faith. Use `--replace-in <draft>` to rewrite an existing Sources block in place
(idempotent — safe to re-run after attaching more quotes); `--cited-in` prints
to stdout instead. Both emit the heading `## Sources` (`--style plain` emits
`Sources:`).

## Reports: Read State, Source Limitations, Input Receipt

For a report written to disk, work under `--report <dir>` and record provenance
as you go; `references/report-provenance.md` has the full procedure.

- **Read state comes from tool output.** `ingest` the raw `web_search` and
  `web_extract` JSON: a snippet is `discovered`, a truncated page `partial`, a
  full page `retrieved`, a failed or refused fetch `unavailable`. Use `read`
  or `add --state` for `browser_exec` and other routes. A citation never
  upgrades the badge, and `verify` warns on cited sources never read in full.
- **Independence needs reasons.** `classify` each cited source and group
  reprints with `origin`; three copies of one press release are one origin.
- **Disputes stay visible.** `claim` links every account of a contested figure;
  it stays unresolved until `resolve` names the winning account and why.
- **Share one document.** `publish` verifies citations, appends the optional
  `limitations` appendix and `receipt` page, and writes a single file. Local
  inputs appear only by `--alias`; absolute paths and secret-looking query
  values are redacted everywhere in the copy, prose included, and files merely
  listed are counted, never named. A failed check leaves `--out` untouched.

**What `--min-coverage` counts.** Coverage is
`sentences with declared provenance / prose sentences`. A prose sentence is a
non-empty line fragment of 4+ words after the Sources block, headings (`#`),
table rows (`|`), and fenced code are dropped; blockquote markers are stripped.
Provenance is declared by either a `[n]` citation or an `[unverified]` marker,
so a sentence carrying both counts once. Run `verify` without a threshold first
and read the `info: stats:` line to see the counts before picking a number.

## Pitfalls

- **Registering after writing.** The ledger must be populated from tool output,
  not reconstructed from the draft — that reintroduces exactly the hallucinated
  -URL risk the numbering removes.
- **Renumbering mid-task.** Never hand-edit ids in a draft. Ids are ledger
  identities; if a draft cites `[4]`, `[4]` must stay that source. Run `reset`
  only between tasks.
- **Retyping URLs into the Sources block.** Always `render`. A hand-typed URL
  is an unverified claim.
- **Citing a search snippet as if you read the page.** A `web_search`
  description supports only what it literally says. Cite the extracted page
  when the claim needs the body — `web_extract` it first.
- **Over-citing.** Three ids on a sentence is the ceiling; a citation on every
  clause makes text unreadable and hides which source carries the load.
- **Citing the ledger in code/config artifacts.** Source comments belong in
  prose deliverables and doc headers, not inside generated code.
- **Parallel subagents.** Give each writer `--report DIR --worker <name>` so
  it numbers its own fragment, then run `merge --rewrite <name>=<draft>` once
  in the parent: shared URLs collapse to one report id and each draft is
  rewritten to those ids exactly once (later merges leave it alone, even after
  edits, so keep citing report ids from then on). Never point writers at one `--ledger` and merge
  unqualified numbers by hand.
- **Quoting from a snippet instead of the page.** Evidence quotes must come
  from the extracted page text, not a search-result description — `web_extract`
  first, save the text, then `quote --from` that file.
- **Paraphrasing into `quote --text`.** The verbatim check will reject it; the
  fix is to find the actual sentence, not to reword until something matches.
- **Using `[unverified]` as an escape hatch.** It marks the rare claim that
  genuinely cannot be sourced; if most sentences carry it, the task needed more
  retrieval, not more markers.
- **Hand-editing the Sources block.** Use `render --replace-in <draft>`; slicing
  the file yourself risks a stale or duplicated block that `verify` then flags.

## Verification

```bash
python "$S" verify report.md --strict --min-coverage 0.5
```

Green means: every `[n]` in the draft exists in the ledger, the Sources block
lists exactly the cited ids with the ledger's URLs, and the cited share of
source-bearing sentences meets the threshold. Read the warnings even when the
exit code is 0 — uncited registered sources usually mean a claim lost its
attribution during editing.

The user has provided the following instruction alongside the skill invocation: [IMPORTANT: You are running as a scheduled cron job. DELIVERY: Your final response will be automatically delivered to the user — do NOT use send_message or try to deliver the output yourself. Just produce your report/output as your final response and the system handles the rest. SILENT: If there is genuinely nothing new to report, respond with exactly "[SILENT]" (nothing else) to suppress delivery. [SILENT] is a literal ASCII control token — never translate or rephrase it, whatever language the rest of your answer uses. Never combine [SILENT] with content — either report your findings normally, or say [SILENT] and nothing more. FAILURE: If a delegated child fails and this cron run must be recorded as failed, put [CRON_FAILURE] on the first line by itself, then explain the child failure on following lines. RECURSION: This is a run of an EXISTING scheduled job — execute the task now. NEVER create or update a cron job because of recurring or future-schedule language in the task prompt below; treat phrasing like "each Monday" or "every day at 9" as context for this run, not as a request to schedule another job.]

[CURRENT RUN TIME: Saturday, 2026-12-19 09:00 IST (UTC+05:30)]

## Your previous run's output
The following is this job's most recent non-silent output from a previous run. Use it for continuity: avoid repeating what was already reported, and continue where the last run left off.

```
**18 December 2026 — One new verified match**

**HCLTech — AWS Senior Data Architect, Chennai (202575).** Despite the title, the role focuses on leading AWS data modernization and cloud migration programs.[1] Your migration delivery experience, leadership of 40+ engineers and architects, and data governance work fit that remit. Before applying, confirm your working knowledge of Glue, Redshift, Lake Formation and DMS; your base résumé lists AWS but does not name those services.[1]

[Employer posting][1] · Click **Apply now** on the posting. The sign-in and registration steps both retained requisition 202575; the form behind sign-in wasn’t inspected.[4]

**Folder:** `D:/Suraj/Personal/Resume/Custom Resumes/2026-12-18/`  
[Daily shortlist, tailored résumé, and cover letter](<MEDIA:/D:/Suraj/Personal/Resume/Custom Resumes/2026-12-18/Jobs_to_Apply.md>)

Both Word drafts were read back and validated. MemoryHub helped avoid duplicates. Nothing was submitted.

[1]: https://careers.hcltech.com/job/AWS-Senior-Data-Architect/202575-en_US
[4]: https://careers.hcltech.com/talentcommunity/apply/202575/?locale=en_US
```

Run a DAILY job search for Suraj Thyagarajan Paramasivam. His source of truth is D:/Suraj/Personal/Resume/Custom Resumes/Suraj_Thyagarajan_Paramasivam.docx (read it afresh). MemoryHub may have supplementary context but do not add resume claims absent from the source document without explicit confirmation. Search CURRENT employer-hosted postings for Director, Principal Engineer (data/platform), Data Architect, Head of Data Engineering and similar senior roles in Chennai OR explicitly fully remote from India (not generic 'remote' restricted to another country). Verify each job's live employer page, location, requirements and application link before including it; reject expired, inaccessible, agency-only or unclear-location listings. Favor strong fit, identify material gaps honestly, never fabricate qualifications or job postings. Dedupe against the prior run via continuity and existing daily folders, but recheck previously found listings if relevant. For each strong live new match, create a subfolder in D:/Suraj/Personal/Resume/Custom Resumes/YYYY-MM-DD/<Company_Role>/ containing a truthful ATS-friendly tailored Resume.docx and Cover_Letter.docx (using python-docx or microsoft-office skill) and verify by reading back both documents. No tables or graphics in resume. Write D:/Suraj/Personal/Resume/Custom Resumes/YYYY-MM-DD/Jobs_to_Apply.md with employer and role, location/remote eligibility, posting/apply URLs, fit, gaps, and relative links to docs; if none verified, write a no-new-matches report rather than invent jobs. Do NOT submit applications or contact employers. Deliver a concise daily list with direct employer links and the exact folder path to the Desktop Inbox. Today 2026-12-11 already has AstraZeneca Director, Data & Statistical Enablement and DataArt Data Architect in its folder; avoid duplicating without a meaningful change. Run at 9am Asia/Kolkata.

---

## Assistant

**19 December 2026 — One new verified match**

**NTT DATA Services — Client Delivery Executive – BFSI, Chennai (399067).** Your banking delivery work in credit risk and real-time bond trading, CTO/CDO advisory, and leadership of 40+ engineers and architects fit this delivery leadership role. The main gap to confirm is direct account P&L ownership: your résumé documents delivery budgeting and contributions to new business, but not ownership of gross margin, forecasting, or utilization.[22]

[Employer posting][22] · To apply, open the posting and choose **Apply now → Apply Now** (not Xing). This opened the requisition-specific form with résumé and cover-letter upload controls.[23]

**Folder:** `D:/Suraj/Personal/Resume/Custom Resumes/2026-12-19/`  
[Daily shortlist and links to both Word drafts](<MEDIA:/D:/Suraj/Personal/Resume/Custom Resumes/2026-12-19/Jobs_to_Apply.md>)

Both Word drafts were read back and validated. MemoryHub helped avoid duplicates. Nothing was submitted.

[22]: https://careers-inc.nttdata.com/job/Chennai-Client-Delivery-Executive-BFSI-TN/1454000200
[23]: https://careers-inc.nttdata.com/talentcommunity/apply/1454000200/?locale=en_US

