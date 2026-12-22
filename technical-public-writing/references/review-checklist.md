# Review checklist and release gates

Usage: for a self-check while drafting, do A + B + the matching genre section + D (when §7.3 requires it); for a review, follow [SKILL.md review mode](../SKILL.md#review-mode-assess-only-do-not-edit) and do A + B + the matching genre section + D, filling in E as the record. Mark inapplicable items **N/A**; do not invent content just to tick the boxes.

**Minimum path when time is short**: for a low-risk blog of about 3,000 words, at minimum do all P0 items in A and B plus the P1 items for the matching genre; mark the rest N/A or "not verified". Reports with performance, security, external commitments, or benchmark results must still go through the full P0/P1 checks and the §7.3 review. A review may spot-check by risk, but must state its scope in E.

> **Severity is decided by consequence alone, not by whether a clause says "must" or "should"**; the full grading table is in [standard.md §7.2](standard.md#72-review-levels). The `[P0]/[P1]/[P2]` tags here are defaults; if the actual consequence is more or less severe, adjust per §7.2 and say so.  
> P0 = factual/credibility/safety consequence, blocks release; P1 = fixable structural or completeness issue, must be fixed or accepted in writing; P2 = polish.

## A. Quick triage (3–5 minutes; do first)

- [ ] **[P0]** Can the superlatives and core numbers in the title, lede, abstract/key takeaways, and conclusion be traced to the evidence ledger or source material within 30 seconds? Is there any "best/first/significant" that cannot be traced?
- [ ] **[P0]** Do the 1–2 most important comparisons give the baseline, conditions, and metric definitions? Is anything omitted that could lead readers to the opposite conclusion?
- [ ] **[P0]** Are there unsupported assertions, fabricated or dubious sources, obvious chart distortion, or privacy/license/safety problems?
- [ ] **[P1]** After one read, can you state the central claim? Does the opening give a concrete problem/result rather than industry boilerplate?
- [ ] **[P1]** Where are the limitations, failures, and untested scope? Are they only in a disclaimer or appendix?
- [ ] **[P1]** What can the reader do after reading? Can the code/data/entry point be found and run?

If any item hits, note the severity and location first; there is no need to expand the full table immediately.

## B. General core checks (adapt to the genre)

### Contract, opening, and structure

- [ ] **[P1]** The primary reader, scenario, central claim, post-read outcome, and boundaries are clear (or can be reconstructed from the title/lede/abstract/end matter). (§1)
- [ ] **[P1]** The title gives the subject + angle/result; the lede gives the concrete problem and finding; the TL;DR is 3–5 complete judgments, not a table of contents or a teaser. (§3.2)
- [ ] **[P1]** H1 + H2 alone (H3 where needed) reconstruct "problem → approach → evidence → boundaries → action"; each section's first paragraph answers that section's question; the conclusion introduces no new claim. (§3.3–3.4)
- [ ] **[P1]** Engineering deep dive/technical report: key changes have "motivation → approach → evidence → cost" and explain a reasonable alternative; other genres apply this where relevant rather than forcing it. (§3.5)
- [ ] **[P1]** Long configuration blocks, derivations, and full tables go in the appendix; the main text has only one detailed home for each explanation, with necessary conditions/contracts kept at the point of use. (§3.3.4)

### Evidence, numbers, and limitations

- [ ] **[P0]** Key claims have evidence (in the ledger or in locatable source material); measured/observed/cited/inferred/opinion/forecast are not mixed; no fabricated data, quotations, cases, or sources. (§2.1–2.2)
- [ ] **[P0]** Cited sources were read in the original, can be opened, and actually support the sentence; quotations are verbatim accurate, translations are marked, and qualifiers/negations/attribution are not rewritten. (§2.3)
- [ ] **[P0]** Core numbers carry a condition package (conditions, baseline, metric, sample/repeat count, variation); where that is not possible, "single run / variance not reported" is stated. (§2.4.1–2.4.3)
- [ ] **[P0]** Comparisons use the same conditions; differing conditions are explicitly labeled; "highest/best/first/only" has a scope, metric, and time, and is backed by a typical value/range or a counterexample; "times / % / percentage points" are not confused. (§2.4.2–2.4.6)
- [ ] **[P0]** Key limitations, failures, or negative results that would change an adoption decision are discoverable in the body or next to the evidence; they are not hidden only in an appendix/disclaimer. (§2.5.2–2.5.3)
- [ ] **[P1]** Inference is not written as causation; untested scope, costs, and what would change the conclusion are stated; the text does not only say "shortcomings remain". (§2.5.1–2.5.2)
- [ ] **[P1]** Licenses, availability, and reproduction entry points for data/code/weights (or the reason they cannot be public) are stated; conflicts of interest are disclosed. (§2.5.4)

### Paragraphs, sentences, and terminology

- [ ] **[P1]** One idea per paragraph; the opening carries the topic sentence; extracting topic sentences reconstructs the argument (reverse outline); paragraphs whose removal loses no fact/condition/boundary have been deleted. (§4.1)
- [ ] **[P1]** Subjects are concrete and verbs are clear; no narration of the writing process, empty transitions, unsupported intensifiers, piled-up parallelisms, or overuse of "not X but Y". (§4.2)
- [ ] **[P1]** One concept, one name; define on first use or give the original term; modality and quantifiers are precise; after cuts and edits, conditions, exceptions, negations, ownership, and consequences are all preserved. (§4.3)
- [ ] **[P1]** Tone matches the genre and the responsibility; no condescension, invented shared experience, or passing opinion off as consensus. (§4.4)
- [ ] **[P2]** Chinese/English usage, numbers, units, punctuation, and the capitalization of code and official names are consistent throughout; bold/italic/emoji are restrained. (§4.5)

### Figures, tables, code, and equations

- [ ] **[P0]** Figures/tables/equations do not distort the data; the same number is consistent across body text, tables, figures, and abstract; source/license is shown. (§5.4, §5.8)
- [ ] **[P0]** Key visual elements are explained in the text; figure/table captions are self-contained with conditions, how to read, conclusion, and sample size; headers that carry numeric values include units and direction. (§5.2–5.3, §5.5)
- [ ] **[P1]** When a claim covers mechanism/experiment/performance/comparison and suits visual presentation, there is a primary figure or table that can explain the core on its own; a short release note or a timeline-only postmortem may be marked N/A. (§5.1)
- [ ] **[P1]** Code runs or is explicitly labeled pseudocode; version/environment, inputs and outputs, and omitted details are covered; no secrets; commands have actually been tested. (§5.6)
- [ ] **[P2]** Alt text exists, information is not conveyed by color alone, and content is readable on narrow screens/in print (where visual presentation is needed). (§5.4)

### AI, authorship, and release

- [ ] **[P0]** Authors have read the key sources and checked numbers/figures/quotations; AI is not used as an evidence source; no invented "hands-on experience"; no sensitive information leaked. (§6)
- [ ] **[P1]** AI involvement is disclosed per applicable policy; where there is no policy, disclosure is recommended; funding/conflicts of interest and other information that could change judgment are disclosed. (§1.6, §6.5)
- [ ] **[P1]** Authors, date, version/scope, citation format, access/reproduction entry points, and corrections/feedback channels are all present; time-sensitive content has an "as-of date". (§7.4)
- [ ] **[P1]** Privacy, security, legal, and brand checks are completed as required by the organization; P0 items are at zero, and P1 items are fixed or accepted in writing. (§7.1, §8.2)

## C. Genre-specific checks

### Technical report / paper
- [ ] **[P1]** The abstract follows "background/gap → method → results with conditions → significance/limitations"; contribution items are specific and verifiable. (§3.2.3)
- [ ] **[P1]** Evaluation protocol (data/version, baselines, metrics, scoring, prompts/sampling, compute), main results, ablations/analysis, and failure cases are all present. (§3.5)
- [ ] **[P0]** Boundaries of applicability, negative results, and risk/safety discussion are discoverable; internal self-tests or subsets are not presented as industry-wide conclusions. (§2.4–2.5)

### Engineering deep dive / technical blog
- [ ] **[P1]** The problem and constraints are concrete; the design overview lets readers retell the main flow; key decisions include alternatives and costs. (§3.5)
- [ ] **[P1]** Result conditions, failure modes, and "when not to use it" are actionable; an adoption/next-steps entry point exists. (§3.5)
- [ ] **[P1]** At around 3,000 words, use the [A′ condensed skeleton](templates.md#a-3000-word-condensed-skeleton) to make tradeoffs rather than filling all nine sections; with no controlled experiment, use the observational style. (templates §2)

### Engineering exploration report
- [ ] **[P1]** The opening identifies the actual problem and the baseline; sections follow the decision-relevant experiments, not a list of commits or generic headings. (template A2)
- [ ] **[P0]** Experiment stages, versions, and comparison conditions are distinguishable; prototype or isolated-metric results are not presented as integrated/end-to-end gains.
- [ ] **[P1]** Regressions, rejected alternatives, and unresolved results that affect the final decision are retained, along with the reason for the next step; no invented trial or personal experience.
- [ ] **[P1]** The conclusion names the retained and excluded paths, selection/fallback conditions, correctness checks, and untested boundaries rather than repeating every intermediate improvement.
- [ ] **[P0]** Revisions preserve the approved version/scope, data, figures, code, sources and disclosures; no unsupported post-version or private evidence is imported. Verify changed content and nearby structure against the source.
- [ ] **[P2]** Series titles, headings, terminology and units are consistent but not mechanically uniform; remove empty transitions, forced contrasts, overstatement, and repeated summaries.

### Release note / launch blog
- [ ] **[P1]** The first screen answers "what shipped, is it available now, why does it matter to me, and how do I use it"; state the model name/version/date/price or migration window. (§3.5)
- [ ] **[P0]** Compatibility with the previous version, breaking changes, known regressions, or rollback information are present; gains are not the only thing reported. (§3.5)
- [ ] **[P1]** Key evidence carries conditions and links to the full report; marketing adjectives do not replace limitations. (§2.4–2.5)

### README / model card
- [ ] **[P0]** The quickstart runs as copied, versions are pinned, and expected output or a verification method is given; secrets have been removed. (§5.6)
- [ ] **[P1]** Weights/version/parameters/context/precision/license/citation/feedback channels are all present; the last updated date is visible. (§7.4)
- [ ] **[P1]** States who it is for and who it is not for, known pitfalls, and rollback; the model card does not present marketing as a capability description. (§2.5, §3.5)

### Incident postmortem
- [ ] **[P0]** Impact and timeline have evidence (time zone, log/metric sources); the causal chain is not just a timeline or a matter of assigning blame to individuals. (§3.5)
- [ ] **[P1]** Response, fixes, verification, and still-open items are clear; remaining risks and monitoring improvements are actionable. (§3.5)

## D. Cold read (real person, one read)

Done by a target reader who was not involved in writing; AI cannot serve as this reader. If any of the five questions cannot be answered, revise and retest; record in [templates.md §7](templates.md#7-cold-read-record-table).

1. State the article's argument in one sentence;
2. Give the two most critical pieces of evidence and their conditions;
3. State one limitation or unverified point the article acknowledges;
4. State what you can do after reading / how to get access;
5. Point out where you lost focus, doubted, or needed to re-read.

**Exemptions**: reports with performance/security/external commitments/benchmark results should have an independent technical review + a cold read by a real person; for experience-based blogs or ordinary release notes, author self-check + a cold read by 1 uninvolved colleague is acceptable. If this cannot be done, state the reason and substitute checks in E, and have the person in charge accept them in writing. Do not tick items by default.

## E. Review record (ready to copy)

```text
Manuscript/version:
Review date:
Reviewer/role: technical reviewer / editor / target-reader cold read / author self-check
Authorization: read-only review / edits allowed
Materials: contract [yes/no]  evidence ledger [yes/no]  raw data/logs [yes/no]  source code [yes/no]  target-reader brief [yes/no]
Material gaps:
Verified scope (numbers/comparisons/quotes/figures/tables/sections):
Unverified scope:
Exemptions or limits (e.g., cold read/independent review not completed, reason, substitute checks, person in charge's written acceptance):

P0 (blocking; must fix):
- Location | Problem | Why it affects readers | Suggested direction

P1 (must address or accept in writing):
- Location | Problem | Why it affects readers | Suggested direction

P2 (optional):
- Location | Suggestion

Verdict: □ Ready to publish (P0=0, P1 addressed/accepted in writing, score ≥80)  □ Publish after fixes  □ Needs restructuring
```

Scoring is for retrospectives and cannot override a gate; the full scoring table is in [standard.md §8.2](standard.md#82-quality-score-for-retrospectives-and-training-does-not-replace-release-gates).
