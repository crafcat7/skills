---
name: technical-public-writing
description: Use when drafting, outlining, rewriting, or reviewing a public technical article, engineering deep dive, engineering exploration report, technical report, model or system report, release note, README or model card, benchmark report, or incident postmortem. Covers the document contract, evidence ledger, structure, prose, figures/tables/code, AI-use safeguards, and release gates. Not for API reference, tutorials, commit messages, or routine internal notes.
---

# Technical Public Writing

Turn technical work into public documentation that **strangers will finish reading, can restate, can verify, and can act on**. Preserve the completeness of facts, conditions, and judgments first; then pursue brevity and flow. This skill sets out editorial judgment and publication standards; the full standard, templates, review checklist, and examples are in `references/`. It contains only generic rules and is not tied to any specific company, project, or case.

## Scope

**Applies to**: technical blogs and WeChat official accounts, engineering deep dives, model/system/algorithm technical reports, release notes, READMEs/model cards, evaluation/benchmark reports, and public incident postmortems.  
**Does not apply to**: API references, introductory tutorials, internal RFCs, or commit messages; you may borrow the principles, but do not force the public narrative onto them. When the user or publishing channel has a formal specification (conference template, brand guide, compliance requirements), follow it first and use this skill to fill the gaps.

**Three tasks**: drafting / rewriting / review. By default, review only reports problems and evidence gaps; **do not edit files without explicit authorization**. When audience, genre, or core data is missing, ask at most 3 questions that block the task; make reasonable assumptions for the rest and list them in the delivery.

## The eight non-negotiables

1. **Contract first, outline second**: primary reader and scenario, a one-sentence central claim that can be challenged, what the reader can do afterward, evidence, boundaries, version, attribution. See [standard.md §1](references/standard.md#1-document-contract).
2. **Every key claim has a row in the evidence ledger**: measured / observed / cited / inferred / opinion / forecast must not be mixed. Without evidence, add it, downgrade the claim, or delete it; citations, data, cases, and "industry consensus" must not be fabricated. See [§2](references/standard.md#2-evidence-and-claims).
3. **Numbers must carry a condition package**: conditions, baseline, metric, absolute and relative change, sample size/repetitions, variation; when you cannot provide them, state "single run / variance not reported" and explain the effect on the conclusion. When reporting only the peak, give typical values or a range in the body, or state when the result does not apply. A bare "N× improvement" must not be written. See [§2.4](references/standard.md#24-numbers-performance-and-comparisons).
4. **Write limitations as a choice guide**: where it applies and where it does not, known failures, untested scope, costs, and the conditions that trigger fallback or a revised conclusion. The limitations must not stop at "there are still shortcomings". See [§2.5](references/standard.md#25-causality-limitations-and-uncertainty).
5. **Headings are the argument**: the main title and H2s alone should reconstruct "problem → approach → evidence → boundaries → action". Each section's first paragraph answers the question; the conclusion introduces no new claims. See [§3](references/standard.md#3-structure-and-narrative).
6. **When cutting, preserve the complete proposition first**: actor, action, condition/timing, modality, negation/exception, ownership/side effects, and failure/consequence — none of them may be lost. Cut drafting chatter, repetitive explanation, and decoration; preserve the tested alternatives, observations, and engineering reasoning that explain a decision, as well as conditions and boundaries. See [§4.3.4](references/standard.md#43-terminology-modality-and-precision).
7. **Figures, tables, and code must carry the argument**: the primary figure can explain the core on its own; captions contain their own conditions and conclusions; the body explains the figure; code must run or be marked as pseudocode; numbers agree everywhere. See [§5](references/standard.md#5-figures-tables-code-and-equations).
8. **Attribution and version are commitments**: author, date, version/scope, license, access/reproduction entry points, conflict-of-interest disclosure, and correction entry points are all present; disclose AI involvement per applicable policy (where no policy exists, disclosure is recommended but not a blocker). Keep a record of major updates; never silently change conclusions. See [§7.4](references/standard.md#74-release-and-maintenance).

## Workflow

### 1. Set the contract and genre

Write the 7-line document contract (template: [templates.md §1](references/templates.md#1-document-contract-fill-in-before-drafting)). Determine the dominant genre:

| Genre | Reader question | Default skeleton |
|---|---|---|
| Engineering deep dive / technical blog | What constraint did they hit, why did they do it this way, and can I borrow it? | Lede → key takeaways → problem/constraints → overview → key decisions and costs → results → failures/boundaries → adoption ([template A](references/templates.md#a-engineering-deep-dive--technical-blog)) |
| Engineering exploration report | What did the investigation reveal, which options were tried, and why did the final implementation take this form? | Concrete tension → baseline → successive experiments and counterexamples → final decisions and fallback → verified results and boundaries ([template A2](references/templates.md#a2-engineering-exploration-report)) |
| Technical report | What is the mechanism, does the evidence support it, and where are the boundaries? | Abstract → introduction/contributions → background/related work → method → implementation/setup → evaluation → limitations → conclusion → appendix ([template B](references/templates.md#b-technical-report--paper-style-report)) |
| Release note / release blog | What shipped, why should I care, how do I use it, and what does it cost? | Changes → evidence → availability/usage → migration/known issues → in-depth report ([template C](references/templates.md#c-release-note--launch-blog)) |
| Evaluation / benchmark report | What was measured, how, and where does it generalize? | Question → protocol → main results → variation/slices → failures → recommendations → reproduction ([template D](references/templates.md#d-evaluation--benchmark-report)) |
| Incident postmortem | What happened, why, and how do we prevent a repeat? | Impact/timeline → causes/contributing factors → response → fix/verification → residual risk ([template E](references/templates.md#e-incident-postmortem--incident-report)) |
| README / model card | What is this, how do I run it, what are the pitfalls, and what is the license? | One-line positioning → features/results and conditions → quickstart (pin versions) → applicability/known limitations → weights/license/citation/feedback ([template F](references/templates.md#f-readme--model-card)) |

### 2. Build the evidence ledger

Before writing the outline, put every key claim from the title, lede, key takeaways, abstract, and conclusion into the evidence ledger ([template §3](references/templates.md#3-evidence-ledger)). Open an experiment/verification list and handle the evidence gaps that would block release first: any number or superlative that existing materials cannot support must be supplemented or deleted. In review, rebuild the ledger first as well, then check whether the body delivers on it.

Source order: your own raw data/code → first-hand public documents (papers, official reports, repositories, model cards, documentation) → attributed secondary analysis. You must read the original text, not rely on search snippets; key links should be locatable to a version/section/commit, with the access date recorded.

### 3. Structure first, sentences second

- Write the H2/H3 headings and, for each section, one sentence on "what this section proves or explains", then run the **headings-only test**. If the H2/H3 headings alone cannot reconstruct the argument, do not write the body yet.
- Open with the concrete problem or result, then give context. Rewrite the abstract/lede/key takeaways after the body is written, so they are promises kept.
- Offer three entry layers within the same piece: 30 seconds = title + lede + 3–5 key takeaways; 5 minutes = body + primary figure/table; 30 minutes = appendices, conditions, and reproduction links. For a short 3,000-word piece, allocate the budget with the [A′ condensed skeleton](references/templates.md#a-3000-word-condensed-skeleton); without a controlled experiment, use observational writing and do not invent baselines or variation.
- Engineering deep dive / technical report: write each key change as "**motivation → approach → evidence → cost**", and give one reasonable alternative plus why it was rejected; for release notes, READMEs, and other genres, use this pattern where it fits rather than forcing it. Do not write a commit-by-commit development diary. An engineering exploration report may follow the causal sequence of the investigation when one result genuinely motivates the next experiment.
- Give each principle a single detailed home; keep the necessary contract where it is used and link to that home. Put full configurations, derivations, and extended tables in appendices.
- The conclusion only closes what has been proven and ends with an action, boundary, or next step; do not write "the future looks bright".

### Engineering exploration writing profile

Use when reconstructing a completed investigation or unifying a series of technical reports. The argument should read as an experienced engineer's account of how the evidence led to a decision, not a feature catalogue or a commit log.

- Start with the concrete problem and baseline. Follow only the attempted approaches whose results affected the next choice; keep rejected or inconclusive experiments and regressions, without inventing trials or personal experiences.
- Separate prototypes from integrated/final implementations, distinct baselines and metrics, and measured outcomes from inferred explanations. Isolated kernel, capacity, or dispatch-count improvements do not establish end-to-end gains.
- Explicitly close with what was retained, what was excluded and why, the fallback/selection conditions, correctness checks, and what remains unverified.
- Prefer precise, direct, idiomatic language and headings that name actual engineering questions or decisions. Remove empty transitions, formulaic contrasts, repetition, and promotional language. For short reports a strong lede may also serve as the main conclusions. Use consistent title conventions, terminology and heading hierarchy across a series without forcing identical section counts.
- When revising, preserve the approved version/date boundary, technical evidence, figures, tables, code, references and disclosures. Do not introduce subsequent maintenance or unrelated results unless the author requests them. Verify edits in place.

See [template A2](references/templates.md#a2-engineering-exploration-report), the [genre-specific checklist](references/review-checklist.md#engineering-exploration-report), and the [fictional before/after example](references/examples.md#12-engineering-exploration-from-feature-list-to-decision-record).

### 4. Draft and self-edit

**Drafting order**: write the problem, method, results, and limitations first; then revise the lede, abstract, key takeaways, and title until they match the evidence. Do not write a flattering conclusion first and then look for data to fit it.

**Self-edit order** (higher-level issues before word-level polish):

1. **Reverse outline**: extract the topic sentence of each paragraph; delete any paragraph whose removal loses no fact, condition, boundary, or action ([template §6](references/templates.md#6-reverse-outline-table)).
2. **Claim check**: against the evidence ledger, check every number, superlative, causal sentence, and comparison; account for the basis of each "highest / first / significant / therefore".
3. **Paragraphs and sentences**: one idea per paragraph; lead with the judgment; use active, concrete verbs; cut writing process, empty transitions, unsupported adjectives, and repeated summaries.
4. **Terms and layout**: one name for one concept; define at first use; precise modality and quantifiers; consistent handling of Chinese and English, units, and punctuation.
5. **Figures, tables, and code**: one point per figure; put conditions in captions; verify code and sources; cross-check all numbers.
6. **Quotations, disclosures, and metadata**: open every link and confirm it supports the sentence; read each quotation in its original source; complete attribution, version, license, AI/conflict-of-interest disclosure, and access entry points.

### 5. Review and cold read

Use [review-checklist.md](references/review-checklist.md). Follow the **single grading table in [standard.md §7.2](references/standard.md#72-review-levels)**: **P0 (factual, credibility, or safety consequence; blocks release) / P1 (fixable structural or completeness problem; must be handled or accepted in writing) / P2 (polish)**. Write every comment as "location + problem + why it affects the reader + suggested direction".

- **P0 examples**: a key claim has no evidence or is factually wrong; wrong data or quotations; a comparison that omits a necessary baseline or condition and is enough to change the conclusion; misleading figures or tables; fabricated sources; leaked private or security information; a missing key limitation that would change an adoption decision; the reader cannot get the claimed minimal workflow to run.
- **P1 examples**: unclear central claim; the opening buries the result; a feature list with no trade-offs; limitations are only vague disclaimers or hidden in an appendix; incomplete comparison/condition disclosure that does not overturn the conclusion; readers struggle to find the access/reproduction entry point.
- **Cold read**: a **real person** who is a target reader and was not involved in writing reads the piece once and answers five questions — the argument, two pieces of evidence and their conditions, one limitation, what they can do, and where they lost focus. AI cannot serve as this reader. If the reader cannot answer, it is a text problem: do not explain first and then ask the reader to answer again.

### Review mode (assess only, do not edit)

Do not start a review by "writing the contract for the author"; proceed in this order:

1. **Align**: confirm the manuscript version/scope, target reader/channel, authorization (read-only review or edits allowed), and available materials (contract, ledger, raw data/logs, source code, links). Mark anything missing "not provided"; do not guess for the author; do not edit the manuscript without authorization.
2. **Reconstruct**: extract 5–10 headline claims from the title, abstract/key takeaways, figures and tables, and conclusion; compare against the ledger if one exists; if not, build a mini-ledger and note "not checked with the author".
3. **Spot-check**: trace the 5 highest-risk items among the numbers, comparisons, and quotations back to the table → figure → first-hand original in turn; mark the rest "not verified". Do not assume a full read means everything is verified, and do not trust the author's ledger by default.
4. **Walk the checklist by genre**: use the general items and the matching genre items in review-checklist; mark inapplicable items N/A. For long reports, check the abstract, primary tables, limitations, and reproduction entry points first.
5. **Report**: give problems by P0/P1/P2 (location + problem + why + suggested direction); attach material gaps, unverified scope, whether the review was read-only, and a verdict (ready to publish / publish after fixes / needs restructuring). Do not give an unactionable "polish it a bit more".

**Independence and exemptions**: reports with performance, security, external commitments, or benchmark results should have an independent technical review + a human cold read; for experience-based blogs or ordinary release notes, author self-check + a cold read by 1 uninvolved colleague is acceptable. When this cannot be done, state the exemption reason and alternative checks in the review record and have the person in charge accept them in writing; the box must not be ticked by default.

### 6. Delivery

After drafting or rewriting, state in the delivery: which files were written or changed; evidence still missing or items unverified; unresolved P0/P1; checks performed. When different genres share the same evidence source, verify that numbers, conditions, and versions agree across documents.

After a review, give an actionable list ordered by severity and do not edit the manuscript directly (unless authorized); do not treat "polish it a bit more" as a comment.

## Common failures and quick fixes

| Symptom | Fix |
|---|---|
| The opening is "With the rapid development of…" | Replace it with a concrete scenario, a counterintuitive fact, or the core result; compress the background to one sentence |
| The title is only a topic; the conclusion is unclear after reading | Add the object, condition, and result/tension; use the subtitle for scope |
| The TL;DR is a table of contents or a teaser | Write each point as a complete judgment with evidence/number/boundary; rewrite it after the body |
| A paper or blog says only "we did A, B, and C" | Add motivation, alternative, cost, and evidence to each item; include at least one boundary or negative result (if there truly is none, state the scope checked) |
| Many numbers, no conditions | Build a "condition package" for every headline number; if you report only the peak, add typical values and a range |
| Limitations say only "there are still shortcomings" | Rewrite them to state who they apply to / do not apply to, untested scope, cost, and fallback/revised-conclusion conditions |
| Many figures, all decoration | Delete them or mark them as non-informative; the primary figure carries the mechanism/evidence, and its caption contains conditions and conclusions |
| Citations are piled up only at the end | Cite near the claim; every citation actually supports a specific sentence; read the original and check qualifiers |
| The article reads like an AI summary | Find adjectives with no object, uniform parallelism, empty summaries, and unsourced numbers; replace them with facts, actions, and judgments |
| Readers misunderstand after shortening | Use the proposition checklist to restore conditions, negations, exceptions, ownership, and consequences; short is not the goal — lossless is |

## References (load as needed)

| File | When to read |
|---|---|
| [standard.md](references/standard.md) | When you need the full standard, clause rationale, genre contracts, review levels, or scoring |
| [templates.md](references/templates.md) | When starting an outline, building an evidence ledger, writing figure/table captions, doing a reverse outline, or recording a cold read |
| [review-checklist.md](references/review-checklist.md) | Self-check, formal review, or pre-release sign-off |
| [examples.md](references/examples.md) | When you need to see weak → strong revisions, a complete fictional example, or are unsure how strictly to apply a rule |

## Red lines for working with AI

- AI may search, compare, outline, rewrite, translate, run consistency checks, and review; **AI is not an evidence source**.
- AI must not be used to make up experiments, data, citations, customer cases, or author experience that do not exist; sensitive material must not be entered into unapproved tools.
- Authors must have read the first-hand source for every key claim, personally verify numbers, figures, and quotations, be able to explain trade-offs and excluded baselines, and have read the revised draft in full. They must not use "AI wrote it" to excuse errors or exaggeration.
- Disclose according to organization, conference, or platform policy; AI must not be used to fabricate "hands-on experience".

The standard, templates, and review rules together make up this skill; if they conflict with an explicit user requirement or a publishing-channel specification, follow the latter first and explain the difference in the delivery.
