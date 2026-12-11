_Saga type: new-product. Status: closed. Filed: 2026-11-16. Closed: 2026-12-11. Amended: 2026-11-18 (localization seam, V12); 2026-11-19 (`./check` offline, `./eval` for model runs: decision 6, V1, V4, V12); 2026-11-20 (eval harness `./eval` delivered: KR 1.2 verified via `./eval`, DEC-007); 2026-11-20 (paired en/nl fixture and `./eval --pairs`: V12 paired ratings delivered: #59)._
_Source issue: none — originated in a Hall saga design session with the Portfolio Manager._

---

## Design Doc

### Problem

Submitters write project ideas in the Dutch Word template for project ideas (*ProjectIdee*) in widely varying ways: some lack a sound business case, some are incomplete, objectives are often not SMART, and the written Dutch is sometimes poor. The template itself does not ask for strategic contribution, departments involved, or complexity — the very criteria the Portfolio Board decides on. Today the Portfolio Manager catches all of this by hand, in feedback rounds by email, before an idea is fit for a Board decision.

**Affected:**
- **Submitter** ((project) manager) — learns what is missing only after the Portfolio Manager's review, and depends on their availability.
- **Portfolio Manager** — carries the full quality check and every feedback round alone.
- **Portfolio Board member** — needs an idea they can decide on without knowing the details, and cannot reliably judge whether it belongs in the portfolio.

**Success horizon:** the system demonstrably assesses, classifies and improves anonymized project ideas the way the Portfolio Manager would. Going live on real ideas then depends only on the confidentiality decision — not on further build work.

### Scope

**In scope:**
1. The Portfolio Manager runs an assessment of a submitted project idea (`.docx`; the Dutch template today) from Claude Code.
2. Assessment per template field: completeness, clarity, SMART objective, business case, contribution per strategic goal, language quality in the document's language — proportionate to the Idea phase (estimates and bandwidths are acceptable).
3. Uncertainty rule: explained uncertainty → **Point of Attention** (carried to the Board); unexplained gap → **Insufficient** + question to the submitter.
4. Classification recommendation — *not a project* / *normal project* / *portfolio project* — with evidence per criterion; the Portfolio Manager confirms.
5. Proposed text improvements as Word tracked changes + comments; the Portfolio Manager accepts/rejects in Word. No invented facts.
6. A separate Board advice (≤ 1 page) per idea.
7. Template revision: new Project Idea template version with three added fields.
8. Localization seam: English is the project's canonical language. Rubric, prompts and fixed output text are English-source and resolve from locale files (`en` canonical, `nl` the first translation). Output follows the language of the submitted document.

**Out of scope:**
- Submitter self-check (explicitly the next cycle).
- Full user-facing localization: language choice per agent, localized versions of the other templates, translation-completeness checks for later gates (next cycle, with the submitter self-check).
- Resolving confidentiality, and running the system on real, non-anonymized ideas.
- Later gates (Definition → Closure), the other five advisors, and the meta-agent orchestrator.
- The Board's Go/No-Go decision itself (DEC-001).
- Workflow integration (email, SharePoint), dashboards, portfolio reporting.

**Dependencies:**
- Strategic goals: the *Strategic Assessment Framework* in `docs/prd/agent-specifications.md` (Project Idea Advisor) is used as-is.
- The current Word template (held locally by the Portfolio Manager, not in the repo).
- ≥ 5 recent project ideas, anonymized by hand by the Portfolio Manager, plus the feedback sent on them at the time — the calibration set.
- For go-live only: a confidentiality decision on sending project ideas to an LLM.

**Risks:**
- **Confidentiality** — project ideas carry budgets, names and plans. Mitigated this cycle by anonymized data only; unresolved for go-live.
- **Inconsistency** — the same idea assessed differently on reruns destroys trust. Mitigated by fixed rubric, structured output and V4.
- **Rewrite drift** — improvements that change the submitter's meaning or hide empty content behind polished text. Mitigated by the no-invented-facts rule (V5) and tracked-change approval (V6).
- **Org data leaking into this public repo** — mitigated by keeping org config and calibration data local (V11).
- **Calibration distortion** — hand anonymization that also "fixes" an idea's weaknesses invalidates the Portfolio Manager's past feedback as ground truth. Weaknesses must be preserved.

### Use cases

| Actor | Action | Success criterion |
|-------|--------|-------------------|
| Portfolio Manager | Runs an assessment on a received `.docx` | Every template field rated Sufficient / Point of Attention / Insufficient, each with a quoted reason from the document, in the document's language |
| Portfolio Manager | Reviews proposed improvements | Accepts or rejects each change individually in Word; nothing changes without acceptance |
| Portfolio Manager | Confirms the classification | Sees a recommendation (not a project / normal / portfolio) with evidence per criterion and records their own call |
| Submitter | Receives the improved document | Sees every change and every open question in Word, without separate explanation |
| Portfolio Board member | Reads the advice on an idea | Can decide from ≤ 1 page, with points of attention listed separately, without reading the full idea |
| Portfolio Manager | Corrects the system's assessment | The correction is recorded as a calibration case; agreement becomes measurable |

### System design

```mermaid
flowchart TD
    A[Submitter sends project idea .docx] --> B[Portfolio Manager starts assessment in Claude Code]
    B --> C[Read docx: header + fields]
    C --> D{Template version?}
    D -->|old, 9 fields| E[Missing fields become questions]
    D -->|new, 12 fields| F[Assess per field]
    E --> F
    F --> G[Classification recommendation<br/>+ strategic contribution per goal]
    G --> H[Tracked changes + comments<br/>written to a copy of the docx]
    H --> I{Portfolio Manager reviews in Word}
    I -->|accept / reject per change| J[Improved docx back to submitter]
    I -->|corrects assessment| K[Calibration case recorded locally]
    J --> L{Complete?}
    L -->|no| A
    L -->|yes| M[Board advice: max 1 page<br/>+ points of attention]
```

**1. Agent Skill, not an application.** The core is runtime-independent: an assessment rubric (fields, SMART check, strategic goals, classification rules), fixed English-source prompts with locale files and structured output, and `.docx` read/write scripts. It runs in Claude Code now and can later sit behind claude.ai or a thin web front end for the submitter cycle without rework. *Tradeoff:* no polished UI — acceptable for one Portfolio Manager, not for many submitters; that is the next cycle's problem.

**2. Proposals as Word tracked changes + comments.** Improvements are written as tracked changes in a copy of the submitted document; questions and points of attention go into comments. The Portfolio Manager approves with Accept/Reject in Word — approval happens where the document lives. *Tradeoff:* generating tracked changes is more involved than writing a fresh document; worth it for auditability and submitter ownership.

**Rewrite rule:** the system may restructure, clarify, make objectives SMART and correct the language. It never introduces facts — no amounts, dates, numbers, benefits or names absent from the original. Missing facts become comment questions to the submitter.

**3. Board advice as a separate document.** The idea belongs to the submitter; the assessment belongs to the system and the Portfolio Manager. The advice holds: summary, classification with evidence, strategic contribution per goal, points of attention.

**4. Classification rules.**

| Level | Criteria |
|---|---|
| Not a project | Part of a department's day-to-day work; no change; single department |
| Normal project | Change, outside day-to-day work; involves multiple departments |
| Portfolio project | A project that additionally contributes to the strategic goals and has high complexity and/or high risk. Investment above a configurable threshold strengthens the case but is not required |

Strategic contribution, complexity and risk are the primary criteria; investment is secondary. "High" complexity and risk are not thresholded: the system gives a reasoned recommendation, the Portfolio Manager decides. Corrections feed calibration, from which thresholds may emerge in a later cycle.

**5. Organization data outside the repo.** This repo is public. It holds only the generic system: rubric, prompts, scripts, the spec's strategic goals as defaults, and synthetic fixtures. Real templates, anonymized calibration ideas, the investment threshold and the term denylist live in a local config folder of the Portfolio Manager. V11 is enforced at two levels: a local pre-push hook for contributor clones (#51 / PR #64), and a CI gate on every PR and push to `main` using an `ORG_DENYLIST` repository secret; CI output shows only file and line locations — matched terms never appear in the public log.

**6. Calibration set.** Local only (anonymized real ideas remain traceable by subject matter). Each calibration case = anonymized idea + the Portfolio Manager's original verdict per field and classification. A local calibration command reports agreement (V2, V3). `./check` (and so CI) is offline and deterministic: scripts, validators and committed synthetic fixtures, no model calls. `./eval` runs the skill on the synthetic fixtures using the Portfolio Manager's own Claude Code login and verifies the model-dependent criteria (V1, V4, the paired-fixture part of V12); CI never runs it. Which of V5–V9 need `./eval` is settled when their KRs are decomposed. *(Amended 2026-11-19.)*

**7. Template revision.** The new Project Idea template version adds Strategic contribution (*Strategische bijdrage*; strategic goals as checklist + short explanation), Departments involved (*Betrokken afdelingen*), and Complexity (*Complexiteit*). The Markdown template in `templates/` mirrors it; the change is logged in the Decision Log per `CLAUDE.md`. The system recognizes both versions. The Dutch field labels are resolved through the `nl` locale, not hard-coded.

**8. No orchestrator yet.** With a single phase there is nothing to orchestrate. DEC-002 (REVISED) stands; the orchestrator arrives with the second phase. This defers, it does not contradict.

**9. Localization seam.** English is canonical: the rubric, prompts, and fixed output text (rating names, comment framing, Board advice headings) are written in English and every user-facing string resolves from a locale file. `nl` is the first translation and must be key-complete. The language of the submitted document is detected (or declared by the Portfolio Manager), and all output for it is in that language: assessment, tracked changes, comments and Board advice. Language must not change the judgement. *Tradeoff:* one extra layer now, instead of tearing out Dutch-only prompts when submitters arrive in the next cycle.

**Rejected alternatives:**
- *Web app first* — too much build for one user; freezes UX before calibration has taught anything.
- *Microsoft 365 Copilot / Word add-in* — licensing and deployment coupling; hard to test in CI.
- *Rewrite into a fresh document* — loses visibility of what changed and blurs submitter ownership.
- *Thresholds for complexity and risk* — no basis yet; recommendation + human decision instead.
- *Dutch-only prompts and output* — fastest for this cycle, but locks the agents to one language and forces a rework when other users arrive.
- *Full localization now* — language choice per agent and localized templates belong with the submitter cycle; building them now widens the saga with no user to validate them.
- *Claude anonymizing the calibration ideas* — would send un-anonymized content to the LLM, i.e. pre-empt the deferred confidentiality decision.

**Open points:**
- Confidentiality of real project ideas — deferred to a later cycle or separate track; blocks go-live, not this build.

### Verification criteria

| # | Criterion | How to prove |
|---|-----------|---------------|
| V1 | Complete assessment: every template field (9 old / 12 new) gets a rating with quoted evidence | Automated in `./eval`: schema validation of the skill's output on all fixtures (100% valid) |
| V2 | Agreement with the Portfolio Manager: field ratings match their original verdict in ≥ 80% of fields, with zero fields they judged insufficient rated Sufficient | Local calibration run on ≥ 5 anonymized ideas |
| V3 | Classification matches the Portfolio Manager's judgement in ≥ 80% of calibration ideas, with evidence per criterion | Local calibration run |
| V4 | Consistency: the same idea assessed 3 times yields identical ratings and classification | Automated repeat-run test in `./eval` on synthetic fixtures |
| V5 | No invented facts: no tracked insertion contains an amount, date, number or name absent from the original | Automated: extract values from insertions, verify against source text |
| V6 | Nothing changes without approval: output contains only tracked changes and comments; Reject All restores the original text exactly | Automated: reject all → text-compare with original |
| V7 | Uncertainty rule: explained uncertainty → Point of Attention; unexplained → Insufficient + comment question | Automated: synthetic fixtures for both cases |
| V8 | Both template versions recognized; fields missing from the old version become questions | Automated: one fixture per version |
| V9 | Board advice ≤ 400 words, containing classification, strategic contribution per goal, and points of attention | Automated length/section check; content judged in calibration run |
| V10 | Improvement quality: the Portfolio Manager accepts ≥ 70% of proposed changes on calibration ideas | Acceptance count in Word during calibration review |
| V11 | No organization data in the repo | Local pre-push hook (contributor clones) + CI gate on every PR and push to `main` (`ORG_DENYLIST` secret); fork PRs warn only |
| V12 | Localization: every user-facing string resolves from a locale file, `nl` has every `en` key; a Dutch document gets Dutch output and an English document English output; the same synthetic idea in `en` and `nl` gets identical ratings and classification | Automated in `./check`: locale key-parity check, no hard-coded user-facing strings. Automated in `./eval`: paired `en`/`nl` fixtures get identical ratings |

### Outcome

Closed 2026-12-11. All three OKRs (#28, #29, #30) are closed.

| # | Result | Verdict |
|---|--------|---------|
| V2 | Field agreement 67% on 7 calibration cases (run 3) | Not met; accepted by the PM (#40) |
| V3 | Classification agreement 43% on 7 calibration cases (run 3) | Not met; accepted by the PM (#41). `not_a_project` needs org knowledge the agent lacks |
| V10 | 26/27 proposals accepted in Word (96%) | Met |
| V11 | Pre-push hook + CI org-term gate | Met |

Rubric tuning stopped after run 3 because 7 cases gave diminishing returns. Agreement is re-measured as cases are added (#127, backlog).

### Appendix

#### A. Field registry files (design point 7)

The field registry introduced by this saga's template revision (#46) lives at:

- `skill/idea-gate/fields.yaml` — machine-readable ordered field list: `id`, `section`, `versions`, `guidance` (English).
- `skill/idea-gate/locales/en.yaml` — English labels and guidance per field; `strategic_contribution.objectives` holds the Strategic Assessment Framework objective list (12 objectives in 3 groups).
- `skill/idea-gate/locales/nl.yaml` — Dutch labels and guidance; key-complete against `en`. v9 guidance verbatim from the source Word template; v12 guidance written in the same style. Strategic objectives remain in English pending a Dutch translation of `docs/prd/agent-specifications.md`.

Decision: DEC-006. Assessment rubrics, `.docx` fixtures, and future localization work read from these files; labels are never hard-coded elsewhere.

#### B. Assessment format and validator (#55)

The assessment format introduced by #55 lives at:

- `skill/idea-gate/assessment-format.md` — format specification: top-level keys, field entry keys, and the five validation rules.
- `skill/idea-gate/scripts/validate_assessment.py` — validator: `validate(assessment, answers) -> list[str]`; exits 1 on violations, 0 when valid.

Field lists are read from `fields.yaml` by version — no field ids hard-coded, so v9 is covered without change.

The answers input format is `{"fields": {"<id>": "<answer text>"}}` — the reader output expected from #56.

#### C. idea-gate skill and rubric (#57)

The agent skill introduced by #57 lives at:

- `skill/idea-gate/SKILL.md` — the seven-step procedure: extract answers with `extract_idea.py`, detect language with `detect_language.py`, infer template version, rate every body field, write `<dir>/<stem>.assessment.json` (the input path with `.docx` replaced, including the directory), validate with `validate_assessment.py` (up to 2 retries), and render a Markdown results table. Rating values are stored as locale keys; all display text goes through `i18n.text()`.
- `skill/idea-gate/rubric.md` — English-only: definitions of `sufficient`, `point_of_attention`, and `insufficient`; quote-selection rule (shortest verbatim excerpt that carries the evidence); reason-writing convention (document's language, ties finding to guidance criterion).

Placeholder sections in `SKILL.md` mark KR 1.4 (uncertainty rule / V7), KR 1.5 (template-version detection), and KR 1.6 (classification) as not yet implemented.

Discovery: `.claude/skills/idea-gate` is a symlink to `../../skill/idea-gate`. Claude Code resolves it on the first open of the repo and surfaces the skill automatically.

#### D. Eval harness: `./eval` and `run_eval.py` (#58)

The evaluation harness introduced by #58 delivers KR 1.2 (V1) and lays the foundation for KR 1.3 (V4).

- `eval` — executable shell entry point; calls `skill/idea-gate/scripts/run_eval.py "$@"`.
- `skill/idea-gate/scripts/run_eval.py` — evaluation logic: discovers fixture `.docx` files, calls `claude -p "Assess <path>" --output-format json` for each (via `default_runner`), reads the resulting `<name>.assessment.json` and `<name>.answers.json`, runs `validate_assessment.validate()`, and writes results to `.eval-out/<timestamp>/`. Reports one line per fixture per run and a `V1: <passed>/<total> fixtures valid` summary; exits 1 unless 100% valid.
- `tests/test_run_eval.py` — pytest tests with a fake runner returning canned JSON; no model calls, so `./check` and CI cover the harness logic.

Options: `--fixture <glob>` (subset of fixtures), `--runs N` (repeat each fixture N times; every run stored separately — the hook V4 / KR 1.3 builds on without comparison logic yet).

Decision: DEC-007 (`./check` offline and deterministic; `./eval` model-driven and Portfolio-Manager-only; V1 and V4 verified via `./eval`, never CI).

#### E. CI org-term gate (#68)

V11 is enforced at two levels:

- **Local pre-push hook** (#51 / PR #64): scans added lines and filenames on every push; uses `~/.portfolio-mgt-agents/denylist.txt`; contributors without a denylist are unblocked.
- **CI gate** (this item): `scan_org_terms.py --all --locations-only --denylist-env ORG_DENYLIST` runs inside the `check` job on every PR and push to `main`. Output is locations only — matched terms never appear in the public log. Fork PRs receive no secret and warn only.

The denylist loading (file and env) and hit-formatting helpers live in `org_terms_io.py`; `scan_org_terms.py` stays under 200 lines.

---

## Plan

<!-- OKR-level only. No individual tasks — those belong on the board. Link each OKR to its tracking issue. -->

| OKR | Verification criteria |
|-----|------------------------|
| [OKR 1 — Every project idea is assessed, classified and summarized for the Board (#28)](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/28) | Template revision, V1 (KR 1.2 — via `./eval`), V4, V7, V8, V9, V12 |
| [OKR 2 — Improvements arrive as tracked changes, no invented facts, nothing without approval (#29)](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/29) | V5, V6 |
| [OKR 3 — The system judges like the Portfolio Manager, no org data in the repo (#30)](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/30) | V2, V3, V10, V11 |

---

## Bug Fixes

<!-- Flat list. No dated headers. One entry per fix: **Title** — one-sentence description. ([#N](link)) -->

**Windows eval crash** — `extract_idea.py` stdout and all other CLI entry points now reconfigure to UTF-8 via a shared `cli_utils.py` helper, `extract_idea.py` adds `--out` to write answers without stdout, `run_eval.default_runner` passes `stdin=subprocess.DEVNULL`, and SKILL.md steps are rewritten as single `python skill/idea-gate/scripts/*` commands to match the headless allow-list. ([#72](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/72))

**Output path missing directory** — `SKILL.md` Steps 1, 2, 5, and 6 now use `<dir>/<stem>.answers.json` and `<dir>/<stem>.assessment.json` (the input path with `.docx` replaced, including its directory) instead of a bare stem; `default_runner` now includes Claude's final reply and any denied commands in missing-file errors; `eval_helpers.py` extracts the error-parsing helper and `load_run_pairs` to keep `run_eval.py` ≤ 200 lines. ([#74](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/74))

**Blank fixture stops on language question** — `detect_language.py` now returns `en` for zero-word documents (all answers empty or whitespace); SKILL.md Step 2 notes that an empty document is assessed in English without prompting the user; the rule is recorded as DEC-008 in the Decision Log. ([#81](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/81))

**All-errored fixture counts as 0 V4 differences** — `compare_runs` now injects a synthetic `[run errors]` entry in `field_diffs` when all runs errored and no field ids are available, so the fixture counts as 1 V4 difference instead of 0. ([#86](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/86))

**Run timeout too short and version double-prefix** — `DEFAULT_RUN_TIMEOUT_S` raised to 1200 s in `eval_runner.py`, overridable with `PMA_RUN_TIMEOUT_S` (invalid values fall back with a stderr warning); `calibrate_report.py` now prints `(v9)` / `(v12)` instead of `(vv9)`. ([#121](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/121))

**Skill cannot read investment threshold in headless eval** — `local_config.py` gains a `--investment-threshold` CLI flag that prints the threshold as an integer or `none`; SKILL.md Step 5 (`investment` criterion) updated to call that command instead of a Python function call, which the headless allow-list rejects. ([#123](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/123))

#### G. Allow-list command shape constraint (#72)

The headless eval harness runs `claude` with `--allowedTools "Read,Write,Bash(python skill/idea-gate/scripts/*)"`. Every command in `SKILL.md` must therefore be a single `python skill/idea-gate/scripts/<script>.py …` with no shell metacharacters (redirection, pipes, `&&`, env-var prefixes, or `-X` flags). `extract_idea.py` accepts `--out <path>` so Step 1 can write `<dir>/<stem>.answers.json` without shell redirection. Future KRs that add new skill steps (KR 1.4, 1.5, 1.6) must follow the same command shape.

#### F. Paired en/nl fixture and `./eval --pairs` (#59)

The English fixture twin and pair comparison mode introduced by #59 deliver the paired-ratings part of V12.

- `tests/fixtures/samples/sample-en.yaml` — English translation of `sample.yaml`; same facts, figures, hedges and omissions, with `locale: en` to select the English locale and `Project IDEA:` as the title prefix.
- `tests/fixtures/pairs.yaml` — machine-readable list of language pairs: `nl` filename ↔ `en` filename.
- `tests/fixtures/make_fixtures.py` — extended with per-sample locale support; samples with `locale: en` load `en.yaml` and use `Project IDEA:`; Dutch samples (no `locale` field) are unaffected and their fixtures remain byte-identical.
- `skill/idea-gate/scripts/run_pairs.py` — pair comparison module: `run_pairs()` runs both fixtures, `compare_ratings()` returns per-field rating mismatches (quotes and reasons are not compared), `report_pairs()` prints mismatches and `V12 pairs: <identical>/<total>`, exits 1 on any mismatch.
- `eval --pairs` — CLI flag; invokes `run_pairs.py` with `default_runner`; pairs sourced from `tests/fixtures/pairs.yaml`.
- `tests/test_run_pairs.py` — 8 pytest tests with canned assessments covering identical ratings, single and multiple mismatches, runner errors, and report output; no model calls.

#### H. Uncertainty fixtures and expectations file format (#77)

V7 (uncertainty rule) is verified by two synthetic v12 fixtures and their expectations files, introduced by #77.

**Fixtures:**
- `tests/fixtures/samples/uncertainty.yaml` (nl) / `uncertainty-en.yaml` (en) — mirror-content fixtures targeting 6 fields: `costs`, `timelines`, and `benefits` carry an estimate or range **plus** a reason or settle date (expected: `point_of_attention`); `budget` is a bare range with no source, `people_involved` is a bare placeholder, and `risks` states uncertainty without any estimate or content (expected: `insufficient`). All remaining fields are clearly sufficient. Each field is annotated with a `# quality:` comment.
- Generated files: `tests/fixtures/idea-v12-uncertainty.docx` / `idea-v12-uncertainty-en.docx`. The pair is registered in `tests/fixtures/pairs.yaml`.

**Expectations file format:**
- Location: `tests/fixtures/expectations/<fixture-stem>.yaml`
- Schema: a single `fields:` map of body field id → rating key. Only the targeted fields are listed; unlisted fields carry no expectation.
- Example:
  ```yaml
  fields:
    costs: point_of_attention
    timelines: point_of_attention
    benefits: point_of_attention
    budget: insufficient
    people_involved: insufficient
    risks: insufficient
  ```

**Integrity check:** `tests/test_expectations_integrity.py` — a no-model pytest suite (runs in `./check`) that verifies every expectations file names an existing fixture, uses valid v12 body field ids, and uses valid rating keys. A separate Item (KR 1.4) makes `./eval` compare actual assessment runs against these files.

#### J. Empty-document language rule (#81)

`detect_language.py` returns `en` when all answers tokenize to zero words (DEC-008). Short non-empty text (1 to `MIN_WORD_COUNT − 1` words) still returns `unknown`. The rule is encoded in the script — deterministic, no model call needed. SKILL.md Step 2 notes that an empty document is assessed in English automatically; the user question fires only on `unknown`. Tests cover: empty text → `en`, whitespace-only → `en`, short non-empty → `unknown`, override beats the empty-document default.

#### I. Uncertainty rule and `question` field (#76)

V7 (uncertainty rule) is now implemented in the skill instructions, rubric, and validator.

**Rubric (`skill/idea-gate/rubric.md`):** A new **Uncertainty rule** section defines two cases:
- *Explained uncertainty* → `point_of_attention`: the answer gives an estimate, range, or provisional value **and** states why it is uncertain or when it will be settled.
- *Unexplained gap* → `insufficient`: empty or placeholder text, uncertainty without an estimate, or an estimate/range without a reason.

**Assessment format:** Every field entry gains a `question` key (enforced by rule 6 in `validate_assessment.py`):
- For `insufficient`: a non-empty question in the document's language asking the submitter exactly what is missing.
- For every other rating: `null`.

The question lives in the JSON now. KR 2.x will surface it as a Word comment in the tracked-changes output.

**SKILL.md:** The `[KR 1.4 — pending]` placeholder in Step 4 is replaced by an instruction to apply the Uncertainty rule and write `question`; the Step 5 JSON schema includes `question`.

**Validator (`validate_assessment.py`):** Rule 6 rejects: a missing `question` key, an empty/null `question` on `insufficient`, or a non-null `question` on any other rating.

#### K. V7 expectations check in `./eval` (#78)

`./eval` now compares each run's ratings against the fixture's expectations file and checks that all `insufficient`-rated fields carry a question.

**New module:**
- `skill/idea-gate/scripts/eval_expectations.py` — `load_expectations(fixture_path)` reads `tests/fixtures/expectations/<stem>.yaml` (returns `None` when absent); `check_run(assessment, expectations)` compares each listed field's rating and counts insufficient fields that have a non-empty question.

**Changes to `run_eval.py`:**
- `_run_one` calls `load_expectations` after validation; when an expectations file exists, `check_run` result is stored in `result["expectations"]`.
- `_report` prints a per-run `V7 M/N ratings, Q/R questioned` line for runs with expectations, then a `V7: M/N ratings matched, Q/R questioned` summary across all such runs. Exit code is non-zero unless both are 100%.
- Fixtures without an expectations file are unaffected; V1 reporting and `--pairs` are unchanged.

**Tests:** `tests/test_eval_expectations.py` — 6 pytest tests with fake assessments (no model calls): full match passes; one wrong rating fails; missing question fails; no expectations file returns `None`; YAML loading with monkeypatching; question present passes.

**Design note:** The expectations format is generic (`field id → expected rating`); V8 (template-version detection) can reuse it without modification.

#### M. `eval_runner.py`, default model, lean headless setup, and usage measurement (#87)

`./eval` now runs on **Sonnet** by default with a lean headless setup, and surfaces usage per run and in total.

**New module:**
- `skill/idea-gate/scripts/eval_runner.py` — `build_claude_command(fixture_path, model)` constructs the full `claude` argv including `--model <model>`, `--strict-mcp-config`, and `--setting-sources project,local`; `DEFAULT_MODEL = "sonnet"`. `parse_usage(data)` extracts `num_turns`, input/output/cache tokens, and `total_cost_usd` from the JSON output dict; returns `None` when all primary fields are absent. `format_usage(usage)` formats a compact `turns=N  in=N  out=N  cache_read=N  cache_create=N  cost=$N.NNNN` string; returns `""` for `None` or empty. `total_usage(usages)` sums a list of usage dicts; returns `None` when all entries are absent.

**Changes to `run_eval.py`:**
- `_run_claude` delegates command construction to `eval_runner.build_claude_command`; calls `eval_runner.parse_usage` on the subprocess JSON output and returns a 3-tuple `(assessment, answers, usage)`.
- `default_runner` wraps `_run_claude` with `DEFAULT_MODEL`; `_run_one` uses starred unpacking (`assessment, answers, *rest`) for backward compat with 2-tuple runners.
- `_report` prints a per-run usage line (`format_usage(r.get("usage")) or "usage unavailable"`) and a `Usage: <totals>` line after the V1/V7/V4 summaries.
- `main()` prints `Model: <args.model>` before the fixture runs; passes `runner=lambda path: _run_claude(path, args.model)`.

**Changes to `cli_utils.py`:**
- `build_eval_parser` gains `--model NAME` (default: `sonnet`).

**Changes to `run_pairs.py`:**
- `_run_pair` uses index-based access (`raw_nl[0]`, `raw_en[0]`) instead of tuple unpacking, so it handles 2- and 3-tuple runners without change.

**Decision:** DEC-009 (`./eval` Sonnet default; lean flags `--strict-mcp-config` and `--setting-sources project,local`; usage measurement). `--bare` explicitly rejected (requires API key, ignores PM's login — DEC-007).

**Design constraint carried forward:** Every future `./eval` extension that adds a runner or interprets runner output must handle both 2-tuple and 3-tuple returns, or migrate all callers to 3-tuple at once.

#### L. V4 consistency check in `./eval` (#84)

`./eval --runs N` (N ≥ 2) now compares every run of each fixture field-by-field and reports per-fixture differences and a `V4` summary.

**New module:**
- `skill/idea-gate/scripts/eval_v4.py` — `compare_runs(fixture_runs)` groups a fixture's result records, extracts `{field_id: rating}` from each run's `assessment` dict, and identifies fields whose rating set is not unanimous. Error runs (no assessment) are represented as `[error]`. `_compare_classification` applies the same logic to the top-level `classification` key when present in any run; absent when none of the successful runs carry it. `check_v4(results)` groups results by fixture, returns `None` for single-run sets, and delegates to `compare_runs` per fixture. `format_v4(comparison)` returns a formatted diff block (empty string when clean). `summarize_v4(comparisons)` returns `("V4: N fixtures, D differences", ok)`.

**Changes to `run_eval.py`:**
- `_run_one` stores `result["assessment"] = assessment` so the comparison module can read field ratings without re-loading files from disk.
- `_report` calls `check_v4`; when comparisons are returned (runs ≥ 2), it prints per-fixture diff blocks for any fixture with differences and then the `V4: N fixtures, D differences` summary line. Exit code is non-zero when D > 0.
- Argument parsing moved to `cli_utils.build_eval_parser(default_glob)` to keep `run_eval.py` ≤ 200 lines.

**`--runs 1` (default):** `check_v4` returns `None`; no V4 output, no change to exit behaviour. V1, V7 and `--pairs` are unaffected.

**Tests:** `tests/test_eval_v4.py` — 14 pytest tests with fake result records (no model calls): identical runs → 0 differences; one differing rating → field named with slash-separated values; classification compared when present; classification skipped when absent; errored run counts as `[error]`; `--runs 1` → `check_v4` returns `None`; grouping by fixture; summarize and format helpers; all runs errored → `[run errors]` entry counts as 1 difference (#86).

#### M. v9 fixtures and deterministic version detection (#90)

**v9 fixtures:**
- `tests/fixtures/samples/sample-v9.yaml` (NL) and `tests/fixtures/samples/sample-v9-en.yaml` (EN) — strong, complete v9 answers covering all 9 body fields; registered as a pair in `tests/fixtures/pairs.yaml`.
- `tests/fixtures/idea-v9-sample.docx` and `tests/fixtures/idea-v9-sample-en.docx` — generated deterministically by `make_fixtures.py`; include header plus the 9 v9 body fields only (no `strategic_contribution`, `departments_involved`, or `complexity`).
- `tests/fixtures/make_fixtures.py` updated: `get_fields_for_version(registry, section, version)` replaces the v12-only getter; sample YAMLs carry a `version` key (`v9` or `v12`, default `v12`) and an optional `name` key to control the output filename.

**Version detection:**
- `skill/idea-gate/scripts/detect_version.py` — reads `<dir>/<stem>.answers.json`; loads v12-only field ids (those whose `versions` list lacks `v9`) from `fields.yaml`; prints `v12` if any v12-only id is present as a key, `v9` otherwise. A v12 document with deleted rows (some v12-only fields absent) is still classified as `v12`.

**SKILL.md Step 3** now runs `python skill/idea-gate/scripts/detect_version.py <dir>/<stem>.answers.json`; the interim rule and the `[KR 1.5 — pending]` placeholder are removed.

**Tests:** `tests/test_detect_version.py` — 17 pytest tests (no model calls): extraction of each v9 fixture finds all v9 fields and lists exactly the 3 v12-only ids in `missing_fields`; `detect_version` returns `v9` for both v9 fixtures, `v12` for all 7 existing v12 fixtures, `v12` for the partial case, and `v9` for a pure-v9 field set; CLI smoke test.

#### O. Proposals format and validator (#97)

The proposals format introduced by #97 lives at:

- `skill/idea-gate/proposals-format.md` — format specification: top-level keys (`source`, `language`, `proposals`, `questions`), proposal entry keys (`id`, `field`, `original`, `replacement`, `reason`), question entry keys (`field`, `question`), the nine validation rules, and the rewrite rule (never introduce facts; missing facts go in `questions`). Granularity decision (2026-12-07): sentence or phrase level — one proposal per span so each change can be accepted or rejected independently.
- `skill/idea-gate/scripts/validate_proposals.py` — validator: `validate(proposals, answers) -> list[str]`; CLI `validate_proposals <dir>/<stem>`; exits 1 on violations, 0 when valid. Checks schema, body-field existence, verbatim occurrence exactly once, non-overlap of spans within a field, replacement differs from original, non-empty required strings, and unique proposal ids.

Fixtures:
- `tests/fixtures/idea-v12-weak.proposals.json` — 3 proposals (background, objective, risks) + 5 questions (background, objective, risks, sponsor, people_involved); validates clean.
- `tests/fixtures/idea-v12-sample.proposals.json` — 2 proposals (background, timelines); validates clean.

Tests: `tests/test_validate_proposals.py` and `tests/test_validate_proposals_rules.py` — 29 pytest tests (no model calls) covering all rules, passing and failing cases. Fixture tests extract answers on the fly from the existing docx fixtures via `extract_idea.py`.

#### N. missing_field_questions and rule 7 (#91)

Fields absent from v9 but present in v12 (`strategic_contribution`, `departments_involved`, `complexity`) are now captured as questions to the submitter in the assessment JSON.

**Assessment format (`skill/idea-gate/assessment-format.md`):** A required new top-level key `missing_field_questions` — a list of `{id, question}` entries in registry order. For v9: one entry per gap field, `question` non-empty. For v12 (newest): empty list. Defined by rule 7 in the validator.

**New module (`skill/idea-gate/scripts/validate_rule7.py`):** `check_missing_field_questions(assessment) -> list[str]` derives expected gap field ids from `fields.yaml` by comparing the detected version against the newest version in the registry — no ids hard-coded. Called from `validate_assessment.validate()`.

**SKILL.md:** Step 4 instructs the skill to write one question per gap field, grounded in that field's `guidance`. Step 5 adds `missing_field_questions` to the JSON schema. Step 7 adds a **Questions for the submitter** table below the ratings table.

The question text lives in the JSON now. KR 2.x will surface it as a Word comment.

#### O. Single-column layout reader (#107)

The real Project Idea template uses a single-column table (label row → answer row) and an inline bold paragraph for header values, not the two-column table the synthetic fixtures use. `extract_idea.py` previously skipped all single-column rows and never parsed the header paragraph, returning 0 fields on every real idea.

**New module (`skill/idea-gate/scripts/layout_readers.py`):** layout-dispatch helpers extracted from `extract_idea.py`. Exports `is_single_column(table)`, `extract_two_column_table`, `extract_single_column_table`, `extract_header_paragraph`. Single-column extraction matches label rows by content (never by row parity); a deleted field row causes the field to appear in `missing_fields` without affecting its neighbours. `extract_header_paragraph` finds an inline `Key: value   Key: value` paragraph by detecting two or more recognisable field keys; label matching uses the full label map plus a prefix map (strips parenthetical suffixes such as "(Naam en functie)") so no label text is hard-coded.

**`extract_idea.py`:** calls `is_single_column` per table and dispatches to the appropriate extractor; also calls `extract_header_paragraph` and merges any parsed header fields not already found in a table.

**`make_fixtures.py`:** gains a `layout` option (`two_column` default, `single_column`). `add_heading_title` adds a Heading 1 paragraph; `add_header_paragraph` builds the inline `Label: value   Label: value   Label: value` paragraph from locale labels; `add_single_column_body` builds the interleaved label/answer table.

**New fixtures:** `idea-v9-real-layout.docx` (nl, v9 fields, `sponsor` row deleted) and `idea-v12-real-layout.docx` (nl, all v12 fields). Both generated from `samples/real-layout-v9.yaml` and `samples/real-layout-v12.yaml`.

**Tests:** 13 new pytest tests in `test_extract_idea.py` and `test_detect_version.py` (no model calls): project name, all present fields extracted, deleted field in `missing_fields`, neighbour fields unaffected, header values, body answer text, no unmatched labels, `detect_version` returns correct version for each new fixture.

#### P. No-new-facts check (#99)

V5 is now enforced deterministically by `check_no_new_facts.py`. For each proposal in a `.proposals.json` file, the check extracts facts from `replacement` and flags any that are absent from the full source text in the paired `.answers.json` (all fields, including header).

**Fact types checked:**
- **Amounts** (€ / EUR prefix, optional k/mln/m suffix) — compared by locale-aware value. `€100.000` (nl) and `€100,000` (en) both normalize to 100,000.
- **Percentages** — numeric value compared; `~40%` in source matches `40%` in replacement.
- **Plain numbers** — integers and decimals not already captured by amounts or percentages.
- **Dates** — numeric (`2024-01-15`, `15-01-2024`) and named-month formats; normalized to `YYYY-MM-DD` for comparison. Month names are sourced from the locale files (`en.yaml`, `nl.yaml` now carry a `months` list).
- **Names** — capitalized non-sentence-initial words absent from the source text and not in locale core vocabulary (labels, guidance, strategic-objective text from the locale files). False positives are acceptable; a flagged proposal becomes a question, not a hard rejection.

**New files:**
- `skill/idea-gate/scripts/fact_extraction.py` — extraction patterns and `check_facts(replacement, source_text, lang) -> list[str]`; ≤ 200 lines.
- `skill/idea-gate/scripts/check_no_new_facts.py` — CLI `check_no_new_facts <dir>/<stem> [--json]`; exits non-zero when any proposal is flagged.
- `skill/idea-gate/locales/en.yaml` and `nl.yaml` — extended with a `months` list.

**Tests:** `tests/test_check_no_new_facts.py` — 20 pytest tests (no model calls): each fact type (amount, percentage, number, date, name) in both `en` and `nl`, flagged for invented facts and passing for source-copied facts; sentence-initial capitals not flagged as names.

#### Q. Tracked-changes writer (#98)

V6 of the pipeline materialises the proposals and assessment as a reviewable Word document. `write_tracked_docx.py <docx> <dir>/<stem>` reads the original `.docx`, `<stem>.proposals.json` and `<stem>.assessment.json`; writes `<stem>.reviewed.docx`; never modifies the input.

**OXML approach:** python-docx 1.2.0 has no tracked-change API. All `w:del` / `w:ins` elements are built with direct lxml manipulation (`oxml_helpers.py`). `run_splitter.py` locates the original span across any run boundary, splits runs at the span edges, inserts the pre-populated `w:del` + `w:ins` elements, and discards the original matched runs. Comments use `doc.part.comments.add_comment()` with `commentRangeStart`/`commentRangeEnd`/`commentReference` inserted via lxml.

**Comment anchoring:** proposal reason → anchored to the del+ins pair; `insufficient` field question → anchored to the first run of the field's first paragraph; `point_of_attention` reason → same; `proposals.questions` and `missing_field_questions` entries → anchored to the field paragraph, or to the document's Heading 1 if the field is absent (v9 doc with v12-only question).

**reject_all / accept_all (`tracked_changes.py`):** reusable helpers that walk all `w:p` elements, replace `w:del` runs with plain runs (reject) or `w:ins` runs with plain runs (accept), and strip comment markup. Used by V6 eval check and by tests to prove round-trip correctness.

**New files:**
- `skill/idea-gate/scripts/oxml_helpers.py` — `make_del`, `make_ins`, `comment_range_start/end`, `comment_reference_run`.
- `skill/idea-gate/scripts/run_splitter.py` — `replace_span(para, original, del_el, ins_el)`.
- `skill/idea-gate/scripts/tracked_changes.py` — `reject_all(doc)`, `accept_all(doc)`.
- `skill/idea-gate/scripts/write_tracked_docx.py` — `apply_all(doc, proposals, assessment, lang)`; CLI entry point.
- `skill/idea-gate/locales/en.yaml` and `nl.yaml` — `tracked_changes.author` key added (key parity maintained).

**Tests:** `tests/test_write_tracked_docx.py` — 8 pytest tests (no model calls): reject_all restores original text exactly (hand-built doc, weak v12 fixture, sample v12 fixture, v9 real-layout fixture), accept_all applies replacements, `w:del`/`w:ins` markup present, output differs from original only in markup.

#### R. V8 template-version check in `./eval` (#92)

V8 adds template-version awareness to the eval harness. An expectations file (`.yaml`) may carry an optional top-level `template_version` key (`v9` or `v12`). When present, `./eval` verifies that `assessment["template_version"]` matches, and for v9 confirms that every v12-only field (`strategic_contribution`, `departments_involved`, `complexity`) appears in `missing_field_questions`.

**Report shape:** per-run V8 line (`V8: version ✓, missing_questions=3/3 ✓`) and an aggregate summary (`V8: M/N versions correct, Q/R missing fields questioned`). Exit is non-zero unless both are 100%.

**Expectations files added:** `idea-v9-sample.yaml`, `idea-v9-sample-en.yaml`, `idea-v12-sample.yaml`, `idea-v12-sample-en.yaml` — each carries only `template_version`; `fields:` is left empty (V8 only; V7 field-rating expectations can be added once real run results are known).

**New file:** `skill/idea-gate/scripts/eval_reporter.py` — extracted from `run_eval.py` to keep `run_eval.py` under the 200-line ceiling; exposes `report(results) → int`.

#### S. Classification, strategic contribution and summary (#93)

`assessment.json` gains three top-level keys: `summary` (≤80 words), `classification` (`level` + per-criterion `finding`/`fields`), and `strategic_contribution` (per-group `contribution`/`explanation`). Validator rules 8–10 live in `validate_assessment_ext.py`. The investment criterion reads the org-local threshold by running `python skill/idea-gate/scripts/local_config.py --investment-threshold` (prints an integer or `none` when unset or the config file is absent; #123); no default is inferred when none is set (DEC-010). On v9, every group is `not_stated`; nothing is inferred from other fields.

#### T. Board advice renderer (#94)

V9 is now delivered. `render_board_advice.py` builds a ≤ 400-word Markdown file from the assessment and answers JSON deterministically — no model writes the advice text.

**New files:**
- `skill/idea-gate/scripts/board_advice_checks.py` — `count_words(text)` and `missing_sections(text, headings)`: reusable functions for the V9 eval check.
- `skill/idea-gate/scripts/render_board_advice.py` — CLI `render_board_advice <assessment.json> <answers.json> --out <board-advice.md>`. Sections in order: title with project name; readiness line; summary; classification (level + per-criterion finding); strategic contribution per goal group; points of attention (fields rated `point_of_attention`, or "None"). Readiness line reads "Not ready for decision: N open question(s)" when any `insufficient` field or `missing_field_questions` entry is present, "Ready for decision" otherwise. Over 400 words → exits 1, no file written.
- `tests/test_render_board_advice.py` — 5 pytest tests (no model calls): complete v12 → "Ready for decision"; v12 with 2 insufficient fields → N=2; v9 → not-stated contributions and N=3 from missing fields; Dutch headings; over-length → exit 1 and no file.

**Updated files:**
- `skill/idea-gate/locales/en.yaml` and `nl.yaml` — `board_advice.readiness.*`, `board_advice.section.*`, `board_advice.classification.level`, `board_advice.none` keys added.
- `skill/idea-gate/SKILL.md` — Step 8 runs the renderer after validation; on length failure, shorten `summary` and classification findings and retry (at most 2 retries).

**Decision:** DEC-011 (Board advice as a Markdown file; always produced; readiness line; 400-word limit).

#### V. V9 board advice check in `./eval` (#95)

`./eval` now verifies every run's Board advice document for V9 compliance.

After each successful run, `run_eval.py` renders `<tag>.board-advice.md` via `render_board_advice.render()`, preserves it in the run output directory alongside `<tag>.assessment.json` and `<tag>.answers.json`, then checks it with the new `eval_v9.py` module. The check verifies three things: word count ≤ 400, all required sections present (`Summary`, `Classification`, `Strategic Contribution`, `Points of Attention`), and the readiness line matches the number of open questions in the assessment. Reuses `board_advice_checks.count_words()` and `missing_sections()` — no logic duplicated.

**Report shape:** per-run `V9: OK (N words)` / `V9: FAIL — <reason>` line and an aggregate `V9: M/N advices valid` summary. Exit is non-zero unless 100%.

**New file:**
- `skill/idea-gate/scripts/eval_v9.py` — `check_board_advice(text, assessment) → {ok, errors, word_count}`, `check_run_v9(result, advice_path)` (file-existence wrapper for tests), `format_run_v9`, `summarize_v9`.

**Tests:** `tests/test_eval_v9.py` — 8 pytest tests (no model calls): valid advice passes; over-400-word advice fails; missing section fails; missing file fails; wrong readiness count fails; `summarize_v9` all-valid, some-fail, and no-V9-results.

#### U. Proposals step and rewrite rule in SKILL.md (#100)

Steps 9 and 10 added to `skill/idea-gate/SKILL.md` complete the rewrite pipeline (V5 + V6).

**Step 9 — Write proposals:** The agent reviews every body field with a non-empty answer and applies the rewrite rule. Proposals are sentence-level (`original`/`replacement`/`reason`); the agent writes `<dir>/<stem>.proposals.json` following `proposals-format.md`. It then:
1. Validates with `validate_proposals.py <dir>/<stem>` (up to 2 retries on violations).
2. Fact-checks with `check_no_new_facts.py <dir>/<stem> --json`.
3. For each `"status": "flagged"` result: removes the proposal from `proposals` and adds a `questions` entry for that field asking the submitter to supply the missing fact.
4. Re-validates after any removals.

**Step 10 — Write reviewed document:** Runs `write_tracked_docx.py <dir>/<stem>.docx <dir>/<stem>`; writes `<dir>/<stem>.reviewed.docx`. Final summary reports tracked changes (proposals surviving the fact check), comments (`questions` entries + `insufficient`/`point_of_attention` fields), and converted proposals (removed by fact check).

**Rubric (`skill/idea-gate/rubric.md`):** New **Rewrite rule** section defines permitted changes (restructure, clarify, SMART objectives, correct language) and forbidden insertions (amounts, dates, numbers, benefits, names absent from source). The fact check is the final arbiter; flagged proposals are always converted to questions.

**Command shapes:** All new SKILL.md commands follow the `python skill/idea-gate/scripts/*.py` allow-list shape from #72. No new Python files — `validate_proposals.py`, `check_no_new_facts.py`, and `write_tracked_docx.py` all existed from #97, #98, and #99.

#### X. V5 and V6 eval checks (#101)

`./eval` now reports V5 and V6 per run and summarises them across all runs.

**New file:**
- `skill/idea-gate/scripts/eval_v5_v6.py` — `check_run_v5(proposals, answers) → {ok, clean, total, errors}` (wraps `check_no_new_facts._run`); `check_run_v6(fixture_path, reviewed_docx_path) → {ok, errors}` (loads both docs, applies `tracked_changes.reject_all`, compares `_collect_doc_texts` — body paragraphs and table cells); `format_run_v5`, `format_run_v6`, `summarize_v5`, `summarize_v6`.

**Modified files:**
- `skill/idea-gate/scripts/run_eval.py` — `_run_claude` unlinks `{stem}.proposals.json` and `{stem}.reviewed.docx` before the run to prevent stale outputs passing V5/V6; reads both after the run; returns 6-tuple. `_run_one` copies proposals and reviewed docx to `out_dir/<tag>.*` for per-run inspection; calls `check_run_v5`/`check_run_v6`; `v5` and `v6` slots added to result dict.
- `skill/idea-gate/scripts/eval_reporter.py` — loads `eval_v5_v6`; prints V5 and V6 per-run lines and summary lines; includes `v5_ok` and `v6_ok` in exit code.

**Missing file rule:** A missing `proposals.json` or `reviewed.docx` for a completed run counts as a V5/V6 failure respectively. Errored runs (runner exception) leave both slots `None` and are excluded from summary counts.

**Tests:** `tests/test_eval_v5_v6.py` — 22 pytest tests (no model calls): `check_run_v5` missing/empty/injected; `check_run_v6` missing/nonexistent/unmodified-copy/different-content/body-paragraph-mismatch; stale-file runner-returns-None scenario; `summarize_v5`/`summarize_v6` all-pass, some-fail, no-results; format functions; `_report` integration for V5 flag and V6 mismatch exit codes.
#### W. `./calibrate` — field agreement (V2) on local cases (#102)

V2 is now measurable. `./calibrate` runs the skill on each local calibration case and reports how closely it matches the Portfolio Manager's original verdict.

**Case format** (`skill/idea-gate/calibration-format.md`): each case lives in `<config dir>/calibration/<case-name>/` with `idea.docx` (anonymized idea) and `verdict.yaml` (PM's field ratings + classification). Template version is detected from the docx via `extract_idea.py` → `detect_version.py`; `verdict.yaml` must cover exactly the body fields of that version.

**`verdict.yaml` schema:**
```yaml
fields:                       # required: one entry per body field of the detected version
  background: sufficient      # sufficient | point_of_attention | insufficient
  ...
classification: normal_project  # required: not_a_project | normal_project | portfolio_project
notes: "optional free text"     # never printed
```

**New files:**
- `calibrate` — shell entry point; calls `skill/idea-gate/scripts/calibrate.py "$@"`.
- `skill/idea-gate/scripts/calibrate.py` — `run_calibration(calibration_dir, out_dir, runner, extractor) → list[dict]`; loads cases, detects version, validates verdict, runs the skill via `run_eval.run_eval()`, compares field ratings. Reports per-case field agreement %, mismatch lines, and total. Exits non-zero if total field agreement < 80% or any PM-`insufficient` field is rated `sufficient` by the system. Outputs go to `<config dir>/calibration-runs/<timestamp>/`.
- `skill/idea-gate/scripts/verdict_loader.py` — `load_verdict(path, body_field_ids) → dict`; raises `ValueError` with one message per violation.
- `skill/idea-gate/calibration-format.md` — case and verdict format reference.
- `skill/idea-gate/scripts/local_config.py` — adds `calibration_runs_dir()`.

**Tests:** `tests/test_calibrate.py` — 8 pytest tests (no model calls): injected runner + extractor; temp directories; full agreement exits 0; partial agreement computed correctly; insufficient→sufficient detected and flagged; below-threshold exit 1; i→s above threshold still exits 1; verdict load error recorded as case error; multiple independent cases; empty calibration dir.

Design point 6. Calibration data never enters the repo.

#### Y. `./calibrate` — classification agreement (V3) (#103)

V3 is now measurable. `./calibrate` reports classification agreement per case and in total, checks evidence-presence per classification criterion, and exits non-zero when either threshold fails.

**New files:**
- `skill/idea-gate/scripts/calibrate_compare.py` — `_compare(assessment, verdict, field_ids) → dict`; adds `criteria_missing_evidence` to the existing field-comparison metrics. `_criteria_missing_evidence(assessment) → list[str]` checks that `strategic_contribution`, `complexity`, and `risk` have non-empty findings; checks `investment` only when the system classification is `portfolio_project` (investment strengthens the portfolio-project case but is not required for other levels — per design point 4).
- `skill/idea-gate/scripts/calibrate_report.py` — `_report(case_results) → int`; tracks classification match counts, computes overall classification agreement %, and prints a `criteria missing evidence` column in the totals line. Exits non-zero if classification agreement < 80% or any criterion has missing evidence.

**Changes to `skill/idea-gate/scripts/calibrate.py`:** Split: `_compare`, `_error_category`, and `_report` moved to `calibrate_compare.py` and `calibrate_report.py` respectively; `calibrate.py` now loads and re-exports them via `_load_module`. Line count reduced from 219 → ~115 (each file ≤ 200 lines).

**Evidence criterion scope:** The issue body specifies _strategic contribution, complexity, risk; investment where stated_. "Investment where stated" is interpreted as: investment criterion checked only when the system's assessed `level` is `portfolio_project`, consistent with design point 4 (investment strengthens but is not required for lower levels).

**Tests:** `tests/test_calibrate_classify.py` — 11 pytest tests (no model calls): classification match recorded; mismatch recorded; no missing evidence when all findings present; missing evidence for `strategic_contribution`, `complexity`, `risk` individually; investment flagged for `portfolio_project`; investment not flagged for `normal_project`; exit non-zero on classification mismatch; exit non-zero on missing evidence; exit zero when all ok.

#### Z. `./calibrate --acceptance` — proposal acceptance rate (V10) (#104)

V10 is now measurable. `./calibrate --acceptance` reads each calibration case's `reviewed-final.docx` and the case's latest `proposals.json` from `calibration-runs/`, classifies each proposal as accepted/rejected/edited, and exits non-zero when the acceptance rate falls below 70%.

**Classification rules:**
- **accepted** — `replacement` is present in the field text and `original` is not.
- **rejected** — `original` is still present in the field text.
- **edited** — neither `replacement` nor `original` is present (the PM changed the text differently); counts as not accepted.

**File convention:** After `./calibrate` runs for a case, the skill writes `idea.proposals.json` to the case directory. `_run_case` now also copies it to `calibration-runs/<timestamp>/<case>/idea.proposals.json` so `--acceptance` can find the latest run's proposals by timestamp. The PM opens the tracked-changes `.reviewed.docx`, accepts or rejects proposals in Word, and saves the result — no tracked changes remaining — as `reviewed-final.docx` in the case directory. File convention documented in `skill/idea-gate/calibration-format.md`.

**New files:**
- `skill/idea-gate/scripts/calibrate_acceptance.py` — `classify_proposal(proposal, field_text) → str`; `run_acceptance(calibration_dir, runs_dir, extractor) → list[dict]`; cases without `reviewed-final.docx` return `{"status": "pending"}`, cases without a proposals.json in `calibration-runs/` return `{"status": "no_proposals"}`.
- `skill/idea-gate/scripts/calibrate_acceptance_report.py` — `report_acceptance(case_results) → int`; prints per-case and total counts; exits non-zero when acceptance rate < 70%; pending cases are reported and excluded from the threshold check.

**Tests:** `tests/test_calibrate_acceptance.py` — 14 pytest tests (no model calls): `classify_proposal` for all three outcomes; integration tests building synthetic `reviewed-final.docx` via `write_tracked_docx.apply_all` + `tracked_changes.accept_all`/`reject_all`; pending and no-proposals status; exit-code tests at and below the 70% threshold; edited proposals counted as not accepted.

#### AA. Rubric recalibrated to idea-stage bar (#124)

`skill/idea-gate/rubric.md` updated per option A decision (2026-12-08). First calibration run showed 35% field agreement; in 32 of 35 disagreements the system demanded definition-phase detail not required at idea stage.

**Changes to `rubric.md`:**
- **Core principle** added at the top of the Ratings section: a field is `sufficient` when the submitter has visibly put significant thought into it; a field is judged on the whole document.
- **Rating level definitions** simplified: `point_of_attention` is an open point that genuinely needs follow-up; `insufficient` is no real thought or a broken explicit field rule.
- **Field rules** section added, overriding the general guidance per field: a role/function is sufficient for Sponsor; PM as TBD is normal for People involved; indicators suffice for Objective/Benefits; a partial estimate suffices for Costs; a range suffices for Budget (verbal individual approval is `insufficient`); milestones suffice for Timelines; described risks with mitigations suffice for Risks (no owner required).
- **Uncertainty rule** extended: open points normal at idea stage are not unexplained gaps.

**V7 fixture expectations updated:**
- `tests/fixtures/expectations/idea-v12-uncertainty.yaml` and `idea-v12-uncertainty-en.yaml`: `budget` changed from `insufficient` to `point_of_attention`. The fixture answer (`€30,000–€50,000`) is a range estimate; the new minimum bar for Budget is "must be specified or at least estimated." The old rule demanded a budget source and formal approval status not required at idea stage.

#### AB. Classification section recalibrated (#125)

`skill/idea-gate/rubric.md` classification section updated per Portfolio Manager's judgement (decision 2026-12-08, option A). First calibration run showed 33% classification agreement (2/6): the system never chose `not_a_project`, over-triggered on supplier dependencies, and escalated ideas with unclear scope.

**Changes to `rubric.md`:**
- **`not_a_project` definition** broadened: now covers work within a department's line responsibility, an existing supplier contract, or regular development or maintenance work with a small team, limited budget, and low risk — even when the work involves preparation, planning, and realisation.
- **`change` criterion** updated: the gate now explicitly includes supplier/contract work and routine maintenance alongside operational routine; an initiative with start/end/deliverables is still `not_a_project` if it fits these patterns.
- **`complexity` criterion** updated: supplier dependencies alone no longer make complexity high. Portfolio-level complexity requires several departments changing together, several systems or integrations with organisation-wide impact, or high uncertainty.
- **`portfolio_project` definition** tightened: requires strategic contribution combined with high complexity or high risk. Investment above the threshold strengthens the case but is not decisive alone.
- **Unclear scope** rule added: when the end goal or current state is still to be determined internally, recommend `normal_project`; note that re-classification may follow after the discovery phase. Breadth alone is not a reason to escalate.
- **Recommendation logic** updated to reflect the above: `portfolio_project` now requires `strategic_contribution` at portfolio level and at least one of `complexity` or `risk` at portfolio level.

#### AC. Reference cases: leave-one-out in-context learning (#126)

`skill/idea-gate/scripts/reference_cases.py --exclude-doc <path> [--max N]` prints up to N (default 5) calibration cases in reverse-recency order, each showing the extracted field answers and the Portfolio Manager's ratings, classification, and notes. The case whose `idea.docx` matches `--exclude-doc` is skipped (leave-one-out), so `./calibrate` measures judgement rather than memory when it runs each calibration case as the assessed document.

`SKILL.md` Step 4 now runs the script with the input document as `--exclude-doc` before rating any field. The cases inform the rating decision; the rubric still governs. Facts, names and amounts from reference cases are never copied into the assessment, summary, Board advice or proposals — the no-new-facts check remains the guard.

With no config dir or no cases the script prints a one-line note and the skill continues unchanged. Nothing from the cases is committed, in fixtures, or printed by `./calibrate`/`./eval`.

#### AD. Field-level ratings, investment weight, line responsibility gate (#132)

`skill/idea-gate/rubric.md` updated per Portfolio Manager's decisions (2026-12-08, run 2 calibration).

**Changes to `rubric.md`:**
- **Core principle** updated: the "judged on the whole document" sentence removed. Field ratings now apply to what is written in the field's own answer only; information appearing only elsewhere does not make a field `sufficient` and should be noted in the `reason`. This applies to field ratings only — the `strategic_contribution` classification criterion on v9 still reads strategic aims anywhere in the document.
- **`investment` criterion** updated: investment above the configured threshold counts towards `portfolio_project` only when the idea also involves high risk, several departments working together, and significant resources (people, time, budget). On its own, or with only one of these, it does not change the recommendation.
- **`change` criterion** updated: the decisive factor is explicitly named as an existing line responsibility or existing supplier contract — small size alone is not decisive. If the document indicates it, recommend `not_a_project`. If plausible but not determinable, recommend per other criteria and state explicitly in the `change` finding that the Portfolio Manager should check whether this falls under an existing line responsibility or contract.
- **Recommendation logic** updated to match the new investment criterion: investment above the configured threshold, combined with high risk, cross-department scope, and significant resources, strengthens the case but is not decisive alone.

**V7 expectations check:** No changes required. All existing field expectations in `tests/fixtures/expectations/*.yaml` stand on the field's own answer; no entry relied on cross-field information to reach its rating.
