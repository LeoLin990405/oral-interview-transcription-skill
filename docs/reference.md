# Pipeline reference: gates, contracts, and conventions

This document holds the detail that the [README](../README.md) summarizes: the full script
inventory, the on-disk project contract, annotation markers, the A/B/C/D editing classes, the
literature genealogy, the QA audit dimensions, and troubleshooting notes. All paths are relative to
the repository root unless stated otherwise.

The toolkit processes a **verbatim transcript** and produces a **de-oralized editorial draft**
(Pass 1). It does not perform speech recognition. The governing principle is fidelity: the recording
is the historical source, and the draft is a minimal-intervention transcription of it.

## 1. Two-pass model

| | Pass 1 · de-oralization (this repository) | Pass 2 · bookification (separate workflow) |
|---|---|---|
| Input | Verbatim transcript | Signed Pass 1 draft |
| Goal | Faithful, readable, reviewable draft | Publication-level prose |
| Reordering | Not allowed; timeline jumps are noted at the end | Allowed by topic or chronology |
| Cutting | No substantive cuts | Redundancy may be cut, facts preserved |
| Voice | Largely preserved | Converted to written register without erasing personality |
| Workflow | `oral-history-master/SKILL.md` | [`pass2-bookify.md`](../oral-history-master/workflows/pass2-bookify.md) |

Pass 2 requires the interviewee's review and signature first. It is documented separately because
the two passes answer to different standards; see
[`pass2-bookify.md`](../oral-history-master/workflows/pass2-bookify.md) for the section-by-section
rules (sentence merging, restructuring, footnote functions, and the list of prohibited rewrites).

## 2. Seven steps and their gates

The master skill is a strictly serial pipeline. Only Step 2 is a hard stop for the user; the
remaining steps advance automatically once their gate conditions are met.

| Step | Role / script | Gate | Produces |
|---|---|---|---|
| 1 | `project_manager.py`, `transcript_ingest.py`, `glossary_extractor.py` | A transcript exists (`txt` / `md` / `docx` / `xlsx`) | `sources/ingested.md`, `work/glossary_candidates.json` |
| 2 | **Surveyor** (agent role) | Step 1 complete | `edit_spec.md`, `term_lock.md` |
| 3 | `chunker.py` | `term_lock.md` locked | `work/chunks/chunk_NNN.md`, `work/manifest.json` |
| 4 | **Editor** (agent role) | Step 3 complete | `work/edited/chunk_NNN.edited.md` |
| 5 | `consistency_checker.py`, `fidelity_checker.py` | Step 4 complete | `review/一致性报告.md`, `review/忠实度报告.md` |
| 6 | `diff_reporter.py`, `filler_scan.py`, `package_review.py`, `report.py` | Step 5 green | Review bundle plus `output/整理稿.md` |
| 7 | **`oral-history-quality-guard`** (companion skill) | Step 6 complete | `review/QA报告.md`, delivery decision |

**The single blocking point** is Step 2: the surveyor presents the editorial plan (genre, intended
use, fidelity level, switches, term table, fidelity red lines, scale estimate) and waits for
explicit user confirmation. Everything after that runs without further prompts.

## 3. Script reference

All scripts require Python 3.9+ and use the standard library only, except for optional `.docx` /
`.xlsx` imports. The shared invocation convention is
`python3 <script>.py <project_name> [--projects-root DIR]`.

| Script | Purpose | Input → output |
|---|---|---|
| `config.py` | Shared contract: directory layout, marker conventions, chunk parameters, `term_lock` parsing | imported by other scripts |
| `project_manager.py` | Create project, import transcript, validate, report progress (`init` `import` `validate` `status`) | CLI |
| `transcript_ingest.py` | Clean, detect speakers, normalize timestamps; never changes wording | `sources/raw.*` → `sources/ingested.md` |
| `glossary_extractor.py` | Scan proper-noun candidates and cluster variants already inconsistent in the transcript | `ingested.md` → `work/glossary_candidates.json`, `work/term_table_draft.md` |
| `chunker.py` | Split into chunks on boundaries, with overlap and progress anchors | `ingested.md` → `work/chunks/chunk_NNN.md` |
| `consistency_checker.py` | Cross-chunk term, label, and marker consistency | `work/edited/*` + `term_lock.md` → `review/一致性报告.md` |
| `fidelity_checker.py` | Three signals: length ratio (error gate), new numbers/proper nouns (suspected invention), dropped uncertainty (false certainty) | chunks vs. edited + `term_lock.md` → `review/忠实度报告.md` |
| `review_diff.py` | Paragraph alignment and word-level redline (library) | called by `diff_reporter.py` |
| `diff_reporter.py` | Review bundle: Markdown, HTML, and Word tracked changes | chunks + edited → `review/对照稿.md`, `审阅稿.html`, `审阅稿.docx` |
| `filler_scan.py` | Flag leftover fillers and repetitions; never rewrites | `edited/` → `review/语气词残留.md` |
| `package_review.py` | Assemble the draft and collect every `⚠` item | `edited/` → `output/整理稿.md`, `review/待核对清单.md` |
| `report.py` | One-page QA dashboard | reports → `review/质检总览.md` |
| `run_pipeline.py` | Orchestrator for the deterministic halves: `prep` (ingest → glossary → chunker) and `check` (consistency → fidelity → diff → filler scan → package → report) | CLI |

The orchestrator is a convenience, not a replacement for the role steps. `prep` also runs the
chunker, so the strict skill order (`term_lock.md` locked before chunking) corresponds to running
the individual scripts instead:

```sh
cd oral-history-master/scripts
python3 run_pipeline.py prep  my_interview
# surveyor fills edit_spec.md + term_lock.md; editor edits each chunk
python3 run_pipeline.py check my_interview
cat ../projects/my_interview/review/质检总览.md
```

Scripts only perform deterministic mechanical work. The de-oralization judgment itself is made by
the editor role, chunk by chunk; no script rewrites prose.

## 4. Project directory contract

`project_manager.py init` creates one project directory per interview:

```text
oral-history-master/projects/<name>/
├── sources/
│   ├── raw.txt              # imported transcript (other formats accepted)
│   └── ingested.md          # cleaned, speaker-separated, timestamps normalized
├── edit_spec.md             # editorial plan (human-readable, sections I–VIII)
├── term_lock.md             # machine-readable contract: voice, switches, terms, red lines
├── work/
│   ├── glossary_candidates.json
│   ├── term_table_draft.md
│   ├── chunks/chunk_NNN.md
│   ├── edited/chunk_NNN.edited.md
│   └── manifest.json        # per-chunk status and progress
├── output/
│   └── 整理稿.md            # cleaned draft (Pass 1)
└── review/
    ├── 对照稿.md
    ├── 审阅稿.html
    ├── 审阅稿.docx
    ├── 待核对清单.md
    ├── 一致性报告.md
    ├── 忠实度报告.md
    ├── 语气词残留.md
    └── 质检总览.md
```

Only `projects/demo/` is committed. Real interview projects are ignored by `.gitignore` so that
confidential material does not enter the repository.

### The `term_lock.md` contract

The contract is written once by the surveyor and re-read by the editor **before every chunk**. It
contains four parts:

1. an interviewee voice profile (self-reference, narrative habits, characteristic phrases, emotional
   intensity);
2. switches: `genre`, `fidelity`, `interviewer`, `dialect`, `completion`, `fillers`;
3. a term table with exactly one canonical spelling per proper noun, plus variants and notes;
4. this interview's specific fidelity red lines (protected jargon, known contradictions, uncertain
   statements).

Chunk content starts with a read-only context block (`〔上文回顾 · 勿整理，仅供衔接参考〕`)
followed by the body to edit (`〔以下为本块正文 · 请整理〕`). The editor writes only the edited body
to `work/edited/chunk_NNN.edited.md`, keeping speaker labels; sentinel lines, context blocks, and
HTML comments must not be copied into the output.

## 5. Annotation markers

These markers are the shared vocabulary of the scripts, the agent roles, and the QA gate. The single
source is [`shared-standards.md`](../oral-history-master/references/shared-standards.md).

| Marker | Meaning | Usage |
|---|---|---|
| `〔…〕` | Meaning-level or debatable change | Only for a slip-of-the-tongue decision, a semantic rewrite, or a substantive cut; pure noise removal is not marked |
| `⚠` | Needs verification | Names, institutions, proper nouns, suspected homophone transcription errors; never changed unilaterally |
| `【问】` | Interviewer's substantive question | Only when `interviewer = retain`; listening noises are deleted |
| `【受访人】` `【采访人】` | Speaker labels | Preserved as given; podcast labels are `【主持】` `【嘉宾】` |

The pipeline explicitly forbids "deleted N fillers / changed N places" statistics. Traceability is
the word-level diff in `review/对照稿.md`, `审阅稿.html`, and `审阅稿.docx`; character counts come
from the diff, not from the model's self-report.

## 6. A/B/C/D editing classes

When operations conflict, the priority is **A protect > C convert > D context > B remove** — keep
rather than delete. The authoritative scale is the paired examples in
[`examples.md`](../oral-history-master/references/examples.md); the classes below explain why.

| Class | Scope | Treatment |
|---|---|---|
| **A · Protect** | Narrative logic and causal judgments, functional emotional expressions, dialect and jargon, contradictions, idiosyncratic phrasing, science-policy terminology, uncertainty | Never touched; contradictions kept and marked `⚠`; dialect is not marked with respelled characters |
| **B · Remove** | Semantically empty fillers, non-rhetorical repetition, interviewer listening responses, procedural pleasantries | Silently deleted, not annotated one by one |
| **C · Convert** | Self-corrected slips (take the final value and annotate), spoken connectives, spoken grammar, grammar-only completion | Conservative, example-calibrated; completion adds grammar, never information; timeline is not reordered |
| **D · Context** | Interviewer speech, dialect handling, completion strength, genre, filler strength | Decided by switches in `term_lock.md` |

Filler strength has two levels: `标准` (standard, the oral-history default) removes only the
semantically empty cases; `加强` (strong, the podcast default) cleans fillers, false starts, and
listening repetitions more aggressively under the same red lines. A-class material is untouched at
both levels.

## 7. Literature genealogy (P0/P1/P2)

Rules were distilled from the oral-history literature below. When rules conflict, P0 outranks P1,
which outranks P2; at the same level the more conservative rule wins. The genealogy was compiled by
methodology collaborator Kelvin (USTC, history of science); the full alignment is in
[`methodology.md`](../oral-history-master/references/methodology.md).

| Level | Source | Main constraint |
|---|---|---|
| P0 | 张藜《如何进行口述史访谈》 | Five-step editing process; record vs. edited transcript; interviewee review and signature |
| P0 | 《中华口述历史工作实务规范（试用版）》(2023) | Six-stage process; sentence-level correspondence; traceable changes; three-party signature |
| P1 | Ritchie, *Doing Oral History* | Transcript and recording complement each other; handling of false starts; dialect is not marked by respelling |
| P1 | 陈墨《口述历史门径》(2013) | Two-edition system; warning against Tang Degang-style rewriting; three core protections |
| P1 | 李向平、魏扬波《口述史研究方法》(2010) | The role of punctuation; information loss when speech becomes text |
| P1 | *The Oxford Handbook of Oral History* | Raw-to-cooked spectrum; shared authority; the methodological value of pauses and hesitation |
| P2 | 熊卫民《对于历史，科学家有话说》(2017) | De-oralize without losing the spoken feel; five footnote functions |
| P2 | 《中国科技史杂志》 scientist interviews | Academic publication format; Q&A vs. self-narrative; transparent editor intervention |
| — | Portelli, "The Death of Luigi Trastulli" | Slips, contradictions, and uncertainty are themselves historical evidence and must not be smoothed away |

The framework concepts belong to the original authors; the A/B/C/D operational system is this
project's alignment of those concepts with executable script checks.

## 8. Review bundle and QA dimensions

| Artifact | Contents |
|---|---|
| `output/整理稿.md` | Clean reading copy: `〔…〕` notes stripped, `⚠` kept, delivery reminder by genre |
| `review/对照稿.md` | Paragraph-level word diff with the full original and edited text |
| `review/审阅稿.html` | Browser review with Word-style red deletions and green insertions, plus original/edited toggles |
| `review/审阅稿.docx` | Word / WPS tracked changes that can be accepted or rejected |
| `review/待核对清单.md` | Every `⚠` with chunk number and context |
| `review/一致性报告.md` | Leftover term variants, speaker labels, marker counts |
| `review/忠实度报告.md` | Per-chunk length ratio and suspected invention / false certainty signals |
| `review/语气词残留.md` | Suspected leftover fillers and repetitions (advisory, not a hard gate) |
| `review/质检总览.md` | One-page delivery dashboard combining the reports above |

The companion `oral-history-quality-guard` skill audits the draft against the original transcript,
one speaker turn at a time, looking for seven violation classes:

1. fabrication (information, names, years, or causality absent from the source);
2. false certainty (hedges such as "probably" or "can't remember" turned into assertions);
3. reconciled contradiction (a self-consistent version invented where the source contradicts itself);
4. erased dialect or personality (jargon, metaphors, and narrative habits normalized);
5. over-completion (grammar completion crossing into content addition);
6. missed `⚠` markers;
7. inconsistent proper nouns.

Each chunk receives `PASS` or `NEEDS FIX`; any `NEEDS FIX` blocks the whole draft, which returns to
the editor and then through Steps 5–6 again. See
[`SKILL.md`](../oral-history-quality-guard/SKILL.md) for the audit worksheet and reporting format.

## 9. Troubleshooting

| Symptom | Cause and action |
|---|---|
| Transcript is `.docx` | `pip install python-docx`, then import the `.docx` file directly |
| Transcript is a timestamped `.xlsx` table | `pip install openpyxl` |
| Speaker not detected | Prefer `受访人：…` / `采访人：…` / `主持：…` / `嘉宾：…` or `问：` / `答：`; without labels the ingest falls back to paragraph handling |
| Consistency report says variants remain | A proper noun is spelled inconsistently; confirm the canonical form in `term_lock.md` and rerun that step |
| Fidelity report raises an error | Longer than expected suggests added content; shorter suggests over-cutting. Rework the named chunk |
| Long interview (100k–200k characters) | After Step 2, switch to split mode per [`resume-execute.md`](../oral-history-master/workflows/resume-execute.md); every new window re-reads `term_lock.md` |

## 10. Tests and CI

```sh
cd oral-history-master
python3 -m unittest discover tests -v   # 24 unittest cases, standard library only
cd .. && make lint                      # py_compile over scripts and tests
make smoke                              # run `check` on the synthetic demo and assert the bundle
```

GitHub Actions runs `py_compile`, the unittest suite, and the demo smoke check on Python 3.9 and
3.12 (`.github/workflows/test.yml`). The smoke step asserts that the HTML contains `<del>` / `<ins>`
and that the Word document contains `<w:del` / `<w:ins`. The demo in
[`projects/demo/`](../oral-history-master/projects/demo) is synthetic; no real interview material is
committed.
