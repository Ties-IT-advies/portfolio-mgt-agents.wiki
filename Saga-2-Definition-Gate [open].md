_Saga type: new-feature. Status: open. Filed: 2026-12-11._
_Source issue: none. It comes from a Hall saga design session with the Portfolio Manager, after [Saga 1 — Idea Gate](Saga-1-Idea-Gate-%5Bclosed%5D) closed._

---

## Design Doc

### Problem

Concept project briefs reach the Portfolio Board when they are not ready for a decision. In the Definition phase a project manager writes the concept project brief. It builds on the approved project idea and adds information from in-depth interviews with subject-matter experts in the organization. Suppliers are not involved until the Ontwerp (design) phase, which starts only after the Board approves the brief. Four things go wrong today:

- Information is missing because subject-matter experts were not involved.
- The content is unclear and not SMART.
- The brief is hard to read because of poor grammar.
- As a result, the Board cannot decide on the brief, and the project stays in preparation.

**Affected:**
- **Portfolio Manager:** reviewing a brief is time-consuming. The comments go back to the project manager with no guarantee that the brief improves.
- **Portfolio Board:** spends time reading and discussing a brief, then cannot decide.
- **Project manager and Opdrachtgever:** frustrated by an extra month of preparation before the next Board meeting.

**Success horizon:** the Board can decide on a concept project brief the first time it is presented: continue to Ontwerp, or stop. The Portfolio Manager's review is shorter, and the project manager can act on it directly.

### Scope

**In scope:**
1. Field assessment. The Portfolio Manager runs it in Claude Code, and every field of the brief template gets Voldoende / Aandachtspunt / Onvoldoende (Sufficient / Point of Attention / Insufficient).
2. Both template versions, the current one and the older one. Missing information always becomes a Word comment with a question.
3. A SMART check on Doelstelling, Gewenst resultaat, Baten and Tijdslijnen (objective, desired result, benefits, timelines).
4. The Portfolio Manager's review points as cross-field Board checks: open decisions, alternatives, budget, risk mitigation, phasing, governance, stakeholders and experts.
5. Readability and grammar proposals as tracked changes, with no new facts.
6. Questions as Word comments, which the Portfolio Manager can send straight back to the project manager.
7. A decision-readiness verdict and Board advice.
8. Template revision, where it is an improvement.
9. Calibration of the 7 anonymized briefs against the Portfolio Manager's verdicts, which they give as Word comments.

**Out of scope:**
- Comparing a brief with its project idea. The brief is assessed on its own.
- Project managers or Opdrachtgevers using the agent themselves. That waits for a closed environment in a future saga.
- Real, non-anonymized briefs. Only anonymized and synthetic data is used.
- Approaching or interviewing subject-matter experts. The agent can only flag that expertise is missing.
- The Ontwerp phase and supplier selection.
- An orchestrator linking the Idea and Definition gates. It is deferred again, see design point 10.
- Org-data gate options C/D and the confidentiality decision.

**Dependencies:**
- Saga 1 building blocks: the `.docx` reader, version detection, the tracked-changes and comments writer, i18n, local config, the no-new-facts check, `./eval` and `./calibrate` with leave-one-out reference cases.
- The current brief template and 7 anonymized briefs. They are in the Portfolio Manager's local config folder and are never committed.
- The Portfolio Manager's verdicts, given as Word comments in a copy of each brief.

**Risks:**
- **7 calibration cases is little.** One brief moves agreement by 14 percentage points, and Saga 1 showed the run-to-run noise.
- **Missing expert involvement can only be inferred** from the brief itself: open decisions, stakeholders who aren't mentioned, alternatives that weren't considered. Expect false positives. They become an Aandachtspunt, never an Onvoldoende on their own.
- **Grammar corrections can shift the meaning.** The no-new-facts check covers them too.
- **Briefs are 2–3 times longer than ideas** (700–1,800 words). Expect timeouts and higher token costs.
- **Decision readiness has no written Board criteria.** The Portfolio Manager's verdicts define it.

### Use cases

| Actor | Action | Success criterion |
|-------|--------|-------------------|
| Portfolio Manager | Runs the assessment on a concept project brief (`.docx`, either template version) | Every field gets Voldoende / Aandachtspunt / Onvoldoende, with a quote from the brief as evidence. Fields that the older template lacks become comments |
| Portfolio Manager | Sends the reviewed brief to the project manager | Every Aandachtspunt and Onvoldoende is a Word comment with a concrete question. The Portfolio Manager only adds their own extra points |
| Portfolio Manager | Reviews the language proposals | Accepts or rejects each one in Word. Reject All restores the original exactly |
| Project manager | Improves the brief using the comments | Every comment names what is missing and where it belongs. No comment says only "unclear" |
| Portfolio Board | Reads the advice on a brief | Sees on one page whether the brief is decision-ready, and if not, which points block it |
| Portfolio Manager | Corrects the assessment | The brief plus their rating comments becomes a calibration case, so agreement becomes measurable |

### System design

```mermaid
flowchart TD
    A[Concept project brief .docx] --> B[Portfolio Manager starts definition-gate in Claude Code]
    B --> C{Template version?}
    C -->|older: Management Samenvatting, Reden, Tijd, Team Structuur| D[Missing fields become comment questions]
    C -->|current: 19 fields + contribution goals| E[Rate each field]
    D --> E
    E --> F[SMART check: Doelstelling, Gewenst resultaat, Baten, Tijdslijnen]
    F --> G[Cross-field Board checks: open decisions, alternatives,<br/>budget, risk mitigation, phasing, governance, stakeholders]
    G --> H[Verdict: decision-ready yes/no + blocking points]
    H --> I[Copy of the brief: comments for every finding<br/>+ language changes as tracked changes]
    H --> J[Board advice: max 400 words]
    I --> K{Portfolio Manager reviews in Word}
    K -->|accept/reject, send on| L[Project manager improves the brief]
    K -->|rating comments in a .verdict.docx| M[Local calibration case]
```

**1. A separate skill, `skill/definition-gate/`, with shared building blocks.** These modules move to a shared module that both skills use:
- the `.docx` reader
- version detection
- the tracked-changes and comments writer
- i18n
- local config
- the no-new-facts check
- the calibrate core

*Tradeoff:* the refactor touches the working Idea gate. It lands first as its own Item, and `./check` plus `./eval` on the Idea fixtures act as the regression net (V15).

**2. A field registry per template version.** `fields.yaml` defines two versions:
- the **older** template: Management Samenvatting, Reden, Tijd, Team Structuur, and no Opdrachtgever row;
- the **current** template: 19 fields in three sections (Project Definitie, Business Case, Project omschrijving), plus a row of five contribution-goal checkboxes.

The revised template from point 8 is added as a third version. Version detection is deterministic, as for the Idea gate. A field that the detected version lacks is not rated: a comment asks for that information instead.

**3. The rubric uses a definition-stage bar.** The Idea gate asked whether the submitter had put significant thought into the idea. A brief has to be **ready for a decision**. Besides the per-field ratings, the rubric adds:
- **SMART check** on Doelstelling, Gewenst resultaat, Baten and Tijdslijnen. Each missing SMART element becomes its own question.
- **Board checks across fields**, taken from the Portfolio Manager's own review practice. Each finding is tied to the field it concerns:

| Check | Finding when |
|---|---|
| Open decisions | A key choice is still open ("nog te bepalen") and it affects the investment or the approach |
| Alternatives | Obvious options were not considered, such as rent vs buy or pilot vs roll-out |
| Budget | Budget already granted is not mentioned, a later phase has no cost line, or internal capacity is missing |
| Risks | A risk has no mitigation or no owner |
| Phasing | There is no close-out or handover phase, or the requirements are not ready before a pilot |
| Governance | No project team meeting or steering group is mentioned |
| Stakeholders and experts | A department affected by the result is missing from Gebruikers or Team |

- **Contribution goals:** if no goal is ticked, or the ticked goals don't match Baten, that is an Aandachtspunt.

**4. Decision readiness is a rule, not a judgement call.** The verdict is "not decision-ready" when:
- a **decision-critical field** is rated Onvoldoende. The starting set is Opdrachtgever, Doelstelling, Scope, Kosten, Tijdslijnen and Risico's; or
- an **open decision** changes the investment.

The verdict always lists the blocking points. The Portfolio Manager's calibration verdicts settle the final set of decision-critical fields. *Tradeoff:* a rule is less flexible than a free model judgement, but the Board can understand it and calibration can test it.

**5. Comments carry the findings; tracked changes only improve the language.** Missing or vague content always becomes a comment with a question. The agent never fills it in, because that expertise has to come from the subject-matter experts. Tracked changes are limited to grammar, readability and structure, at sentence level. The Saga 1 no-new-facts check also covers them.

**6. Board advice of at most 400 words.** It contains the decision-readiness verdict, the blocking points, the other points of attention and a short summary. Classification was settled at the Idea gate and is not repeated.

**7. Calibration from Word comments.** The Portfolio Manager writes their verdict as Word comments in a copy of the brief. A deterministic parser reads them:
- `Voldoende:` / `Aandachtspunt:` / `Onvoldoende:` on a field heading: that field's rating.
- `Besluitrijp: ja|nee` on the title: the decision-readiness verdict, with the Board's actual decision if known.
- `Ontbreekt: <field>`: a field that the older template lacks.

A comment that doesn't follow this layout is reported with its location, never skipped (V14). Cases are stored locally as `definition-calibration/<case>/brief.docx` plus `brief.verdict.docx`. `./calibrate --gate definition` reports field agreement and decision-readiness agreement. Learning from earlier cases reuses the Saga 1 leave-one-out reference-case mechanism. The Portfolio Manager's comments that are not ratings serve as examples of the tone and content the agent's comments should have.

**8. Template revision.** Proposed additions, drawn from the Portfolio Manager's review comments:
- a new field **Open beslispunten** (open decisions): what is still to be decided, by whom, and by when;
- Kosten prompts for budget already granted;
- Project Aanpak prompts for a close-out and handover phase;
- Team prompts for governance (project team meeting, steering group).

The Markdown template in `templates/Project Brief Template.md` is updated to match, and the change is logged in the Decision Log. The organization's own `.docx` template stays local.

**9. Synthetic fixtures.** CI and `./eval` use committed briefs with no organization data:
- a current-template sample
- a current-template weak brief, with seeded gaps for V4 and V5
- an older-template brief
- an incomplete brief containing only Project Definitie
- one long brief of about 1,800 words for V18
- one English brief for V17

**10. Orchestrator deferred again.** Saga 1 (design point 8) expected the orchestrator to arrive with the second phase. In this saga the Portfolio Manager runs each gate separately, and no gate consumes another gate's output. The orchestrator arrives when a gate needs the previous gate's result. The deferral is logged as an amendment note on DEC-002 (REVISED).

**Rejected alternatives:**
- *Extending `idea-gate` with a brief mode:* the skill (319 lines) and its rubric would mix two quality bars.
- *Copying the Saga 1 scripts:* two copies drift apart, and Saga 1's run of fixes shows how fast.
- *Letting the agent fill in missing content:* breaks the no-new-facts rule, and the expertise has to come from the experts.
- *Decision readiness as a free model judgement:* can't be calibrated or explained to the Board.
- *Rating per section instead of per field:* coarser than the Portfolio Manager's comment practice, and not comparable with Saga 1.
- *Comparing the brief with the project idea:* only one calibration case has its matching idea, so it can't be measured. Revisit once more pairs exist.

**Open points:**
- The final set of decision-critical fields: settled by the calibration verdicts. It does not block the design.
- Running time on long briefs: the timeout is configurable and measured in the first `./eval` (V18).

### Verification criteria

| # | Criterion | How to prove |
|---|-----------|---------------|
| V1 | Complete assessment: every field of the detected template version gets a rating with quoted evidence. A field the older template lacks becomes a comment, not a rating | `./eval`: schema validation on all fixtures (100% valid) |
| V2 | Version detection: the older, current and revised templates, plus an incomplete brief (Project Definitie only), are each recognized | `./eval`: one fixture per variant. Also all 7 calibration briefs detected correctly in `./calibrate` |
| V3 | Every Aandachtspunt and Onvoldoende has a Word comment on its field with a concrete question (what is missing, where it belongs) | `./eval`: comments counted against findings, 100%. The validator rejects comments without a question |
| V4 | SMART check: every missing SMART element in Doelstelling, Gewenst resultaat, Baten or Tijdslijnen gives its own question | `./eval`: fixture with known gaps plus an expectations file, 100% detected |
| V5 | Board checks: each of the 7 checks fires on a fixture seeded with that gap, and none fires on the complete sample fixture | `./eval` expectations: 7/7 detected, 0 false findings on the sample |
| V6 | No new facts: no tracked insertion contains an amount, date, number or name absent from the original | Automated: Saga 1 V5 check reused, 0 violations |
| V7 | Nothing changes without approval: Reject All restores the original text exactly | Automated: Saga 1 V6 check reused |
| V8 | The decision-readiness verdict follows the rule: "not ready" exactly when a decision-critical field is Onvoldoende or an open decision changes the investment. The blocking points are always listed | `./check`: deterministic validator on the assessment output |
| V9 | Board advice is at most 400 words and contains the verdict, the blocking points, the points of attention and a summary | Automated length and section check (Saga 1 V9 reused) |
| V10 | Consistency: the same brief assessed 3 times gives identical ratings and verdict | `./eval --runs 3` on the synthetic fixtures |
| V11 | Field agreement with the Portfolio Manager is at least 80%, and no field they rated Onvoldoende is rated Voldoende | `./calibrate --gate definition` on the 7 briefs |
| V12 | Decision-readiness agreement on at least 6 of 7 briefs, and **no brief the Portfolio Manager judged not ready is rated ready** | `./calibrate --gate definition` |
| V13 | Acceptance: the Portfolio Manager accepts at least 70% of the language changes **and** keeps at least 70% of the agent's comments (a deleted comment counts as rejected) | `./calibrate --acceptance --gate definition` on `reviewed-final.docx` |
| V14 | The Portfolio Manager's rating comments are parsed deterministically. A comment that doesn't follow the agreed layout is reported with its location, never skipped | `./check`: unit tests on the comment parser, including malformed comments |
| V15 | The shared-module refactor does not change the Idea gate | `./check` passes, and `./eval` on the Idea fixtures gives identical V1 and V4–V9 results before and after the move |
| V16 | No organization data in the repo | Saga 1 V11 reused: pre-push hook plus CI gate |
| V17 | Localization: every new user-facing string comes from a locale file, and `nl` has every `en` key. An English brief gets English output | `./check` key parity, plus one English fixture in `./eval` |
| V18 | Running time: a brief of about 1,800 words finishes within the configured timeout on the default model | `./eval`: running time logged per fixture, with one long fixture |

**If V11 or V12 misses its threshold** (agreed 2026-12-11): the result is recorded as a measured baseline, as Saga 1 did for V2/V3, and the saga can still close. The exception is V12's hard condition, which must always hold: no brief the Portfolio Manager judged not ready is rated ready.

### Appendix

_No appendices yet. Add lettered sections (A, B, …) for reference material that supports the design but does not belong in the main doc._

---

## Plan

<!-- OKR-level only. No individual tasks — those belong on the board. Link each OKR to its tracking issue. -->

| OKR | Verification criteria |
|-----|------------------------|
| [OKR 4: Every concept project brief is assessed completely, gets a reasoned decision-readiness verdict and is summarized for the Board (#134)](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/134) | V1, V2, V4, V5, V8, V9, V10, V15, V17, V18; template revision (KR 4.2) |
| [OKR 5: Findings reach the project manager as questions and language improvements that never add facts or take effect without approval (#135)](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/135) | V3, V6, V7 |
| [OKR 6: The Definition gate judges like the Portfolio Manager, without organization data reaching the public repo (#136)](https://github.com/Ties-IT-advies/portfolio-mgt-agents/issues/136) | V11, V12, V13, V14, V16 |

---

## Bug Fixes

<!-- Flat list. No dated headers. One entry per fix: **Title** — one-sentence description. ([#N](link)) -->

_No bug fixes filed yet._
