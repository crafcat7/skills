# Templates and writing forms

These templates turn the rules in [standard.md](standard.md) into structures you can fill in directly. Text in brackets is a prompt; delete it if it does not apply, and do not publish with empty fields. **Templates prevent omissions; they do not replace judgment**: if the evidence does not fit a field, change the structure; do not invent content.

> Project names and numbers in these templates (for example, P95 dropping from 2.9 s to 1.7 s) are fictional examples and must not be treated as facts.

## 1. Document contract (fill in before drafting)

```text
Readers and scenario: [who reads this, at what moment, with what task; what they already know and do not know]
Central claim: [a one-sentence judgment; include scope/conditions; ideally something evidence could overturn]
After reading, they should be able to: [explain a mechanism / make a tradeoff / reproduce a result / use a capability correctly]
Core evidence: [measurements, code, data, or primary literature; list the 2–4 most critical items first]
Genre and boundaries: [engineering deep dive / technical report / release note / benchmark report; what is out of scope, what is unverified]
Version and scope: [model, software, dataset, hardware, dates; as-of date for information that changes]
Authorship and responsibility: [author/team, corrections channel, required disclosures]
```

Check: show the contract to a colleague who does not know the project. Can they say who the piece is for, what it claims, and on what basis? If not, do not write the outline yet.

## 2. Default skeletons

Length follows the evidence and the reader's task; there is no hard word count. The usual ranges are reference budgets only: 500–1,500 words for a release note; 2,500–8,000 words for an engineering deep dive; technical reports follow the conference, journal, or organization template and make full use of appendices. **Every cut should preserve the claim, conditions, and boundaries.**

### A. Engineering deep dive / technical blog

```markdown
# [Subject + specific angle/result; avoid a bare project name]
## [Optional subtitle: method, limitation, or reader benefit]

[Lede, 2–4 paragraphs: concrete problem/phenomenon → what this article found or changed → result and significance; no industry survey]

## TL;DR / main conclusions
- [Judgment 1: with a condition or number]
- [Judgment 2]
- [Judgment 3: a boundary or cost]

## Where the problem lies
[Specific scenario, failure symptom, scope of impact; give the first key number or example; explain why existing approaches fall short]

## Constraints and tradeoffs
[List the conditions that actually constrained the design: latency/cost/compatibility/hardware/team/time]
[A table: how options A/B/C differ under the key constraints; if possible, explain why B was rejected]

## Design overview
[One paragraph on how the system works; reference Figure 1; define new components; let readers sketch the main flow in their own words]

## Key decision 1: [the choice itself]
[Problem to solve → alternatives → why this one → cost/new risk]
[Evidence: data, prototype, or failure case]

## Key decision 2: [the choice itself]
[...]

## Results
[Evaluation/launch conditions, baseline, metric, primary results table or figure; report variation or repeat count]
[Ablation or control: which change produces the gain]
[Do not report only the best slice]

## Failures, costs, and boundaries
[Under what conditions it fails / gains shrink / costs rise; what was not tested; what would change the conclusion]
[Real failure cases or customer impact are stronger than generic disclaimers]

## How to adopt it / next steps
[Prerequisites, entry point, minimal usage steps, migration notes; or the next validation plan]
[Code/data/config links, license, acknowledgments]

## References
[Primary sources cited in the text, matched one by one]
```

**Common mistakes**: starting from the team's founding; writing along the development timeline; saying only "we did A, B, and C" without alternatives or costs; a results table with no baseline conditions; hiding limitations in a single closing line such as "still needs improvement".

### A′. 3,000-word condensed skeleton

At a target of about 3,000 words, do not fill in every section of template A. The following is a starting budget that can move up or down with the amount of evidence; when you go over budget, cut process, repetition, and decoration first — not conditions or boundaries.

| Part | Reference budget | What to keep |
|---|---:|---|
| Lede | 200–250 words | Concrete problem, central finding, why it matters to the reader |
| TL;DR / main conclusions | 120–180 words | 3 complete judgments (with a condition or cost) |
| Problem and constraints (merged) | 500 words | Failure symptom or contradiction + real constraints + why existing approaches fall short |
| Design overview | 250 words | One paragraph on the mechanism + 1 primary figure or table |
| Key decisions (keep only 1) | 500 words | Alternatives, rationale, cost; compress other decisions into one paragraph or put them in an appendix |
| Results | 350 words | Conditions, baseline, main result, 1 ablation or control |
| Failures and boundaries | 350 words | When it does not apply, untested scope, cost, what would change the conclusion |
| How to adopt / next steps | 150 words | Entry point, minimal steps, migration notes |
| References | 0 (inline links) | Cite at the point of use; do not add a separate reference page |

That totals about 2,400 words of body text; with headings, figure and table captions, and a few transitions, about 3,000 words. You can merge "Constraints and tradeoffs" into "Where the problem lies" and recast the second key decision as "We also considered...". In the table, "Design overview" and "Key decisions" are the first places to compress; limitations and conditions are the last to cut.

**When there is no controlled experiment or A/B data**: downgrade claims to "observational" — state the observation window, sample size and denominator, subject/workload, and counterexamples or exceptions; use "pre-/post-launch observation" or "replay" rather than "treatment group / control group", and make no causal claims. The central claim can be "under X conditions we observed Y; causality is not yet established". Do not invent baselines, experiments, or variation; a "primary figure" is not required, but a table, example, or verifiable log is. For release notes that affect user decisions, state explicitly that "no controlled experiment was run".

### A2. Engineering exploration report

Use when the document is a retrospective of an investigation rather than a formal paper, launch announcement, or commit log. A series may share a project-title prefix and numbering convention; give each report a specific subject and use the number of sections the evidence requires.

```markdown
# [System/project]: [specific engineering question or decision]
[Optional subtitle: workload, hardware, version, or comparison scope]

[Opening: concrete symptom or tension; one measured observation;
the decision this investigation was meant to inform.]

## 1. [Locate the actual problem]
[Baseline and context; distinguish what is observed from what is suspected.]

## 2. [Try a specific approach]
[Why this was worth trying; relevant implementation detail; test conditions;
results, including the cases that changed the next decision.]

## 3. [Follow the evidence to the next experiment]
[Alternative, counterexample, regression, or uncertainty; what was changed
or ruled out. Do not invent a trial to fill this section.]

## 4. [Recheck results and correctness]
[Comparable before/after data; repeat count/variation, semantics,
compatibility, and distinct metrics or baselines where appropriate.]

## 5. [Final decisions and applicability]
[What remained in the implementation, what was excluded and why,
selection/fallback conditions, costs, and what is still unverified.]

## Appendix / evidence and reproduction
[Versions, configurations, full logs/tables, original sources and links
as appropriate. Keep decisive conditions next to the claims they qualify.]
```

Merge sections for a short piece instead of repeating the opening or ending. Prefer section titles that name the actual experiment, symptom, or choice to the bracketed placeholders. Chronology is useful only when the result of one experiment explains why the next was needed. Keep cold/warm runs, prefill/decode, peak/cumulative allocations, isolated operations/end-to-end measurements, or analogous dimensions separate where relevant; retain negative and incomplete comparisons with their actual conditions. Preserve the original document's version boundary and evidence when rewriting; do not import later maintenance or unpublished data into the public version.

### B. Technical report / paper-style report

```markdown
# [Method/system name]: [specific contribution or finding]

[Authors], [Affiliation] · [Version/Date]

## Abstract
[Background/gap, 1–2 sentences] → [Method/key mechanism, 1–2 sentences] → [Core result with conditions, 1–2 sentences] → [Significance, availability, or limitations, 1 sentence]

## 1 Introduction
[Make the problem's importance concrete: who is harmed or constrained, in what scenario; give the scale or evidence]
[Existing methods' capabilities and gaps; why this is not just another parameter tweak]
[Our core idea; the most fundamental difference from existing methods]
[Main contributions (3–4, specific and verifiable)]
[Overview of main findings (numbers + conditions)]

## 2 Background and related work
[Necessary terminology/problem formulation; keep only what later sections use]
[Organize as "what it solves → how → limitations → relation to our work"; no author lists]

## 3 Method / architecture
[Overview + Figure 1; component responsibilities and data flow; assumptions]
[Each mechanism: what problem it solves → how → why it works → cost/boundaries]
[Complexity, theoretical properties (if any); put full derivations in the appendix]

## 4 Implementation and training / experimental setup
[What readers need to reproduce: data, models, hardware, hyperparameters, optimizer, training stages, inference configuration]
[If the full configuration is too long, summarize it in the main text and put the decisive parameters there, with the full table in the appendix]

## 5 Evaluation
### 5.1 Setup and baselines
[Task/data version/splits, metrics, baselines, prompts and sampling, scorers, compute]
[Contamination or leakage controls; for items that do not apply, write "not done" and its impact]

### 5.2 Main results
[Primary table/figure: with baselines, units, sample size, variation; explain comparison fairness in the text]
[Absolute values and relative changes; do not report only the best value]

### 5.3 Ablations and analysis
[Which component produces the gain; whether alternative explanations were ruled out; slice/failure analysis]

### 5.4 Cases and failures
[Concrete success/failure examples; anomalous samples; extrapolation risks]

## 6 Limitations, risks, and impact
[Conditions of applicability; unvalidated extrapolation; cost, error, failure modes; safety/ethics/deployment risks]
[What results would change the conclusion; do not hide negative findings]

## 7 Conclusion
[Answer the questions from the introduction; introduce no new results; give next steps or an entry point]

## References
[Only sources actually cited in the text]

## Appendix
[A Full hyperparameters/prompts/data notes; B extended tables; C reproduction steps/license/compute; D notation and derivations]
```

**Abstract formula**: `For [specific problem/gap], we propose/implement [method], which addresses [where existing approaches fail] through [key mechanism]. On [conditions/data], [metric] changes from [A] to [B]; [supporting evidence]. The results hold only within [scope]; [code/data] at [link].`

**Contribution item formula**: `We [propose/implement/measure] [specific object], improving [metric] from [A] to [B] under [conditions] (against [baseline]); this [explains what / enables what].` Avoid "we propose a novel framework" and "achieve significant results".

### C. Release note / launch blog

```markdown
# [Product/model name] [version]: [one-line change or reader benefit]

[One sentence: what is available now, who it is for, the most important result. Put the date/version somewhere prominent]

## What changed in this update
- [Change 1: not a feature name, but a change in capability/behavior]
- [Change 2]
- [Change 3]

## [Optional] Key evidence
[1–2 figures/tables: main results, conditions, baselines; explain in the text; link the full report/evaluation]

## Availability and usage
- Availability: [Web/App/API/weights/regions/date]
- Price/quota/license: [if applicable]
- Minimal usage: [3–8 lines of code or commands, or a link to the quickstart]

## Migration, compatibility, and known issues
[Breaking changes, deprecations, default behavior changes, known regressions or limitations, rollback path]

## Further reading
[Technical report, documentation, model card, changelog, feedback channel]
```

**Common mistakes**: offering only "big launch" hype and performance rankings, without "is it available now, how do I use it, what does it cost"; writing a release note as a paper abstract; hiding regressions or price changes from the previous version.

### D. Evaluation / benchmark report

```markdown
# [Evaluation name]: [what question it answers, and within what scope]

## Question and decision
[Why measure; what decision the results will support; what this evaluation does not attempt to answer]

## Protocol
- Tasks and data: [sources, versions, splits, time range, deduplication/contamination controls]
- Baselines: [model/version, configuration, whether re-run]
- Metrics and scoring: [definitions, units, scorers, prompts, sampling parameters, random seeds]
- Run conditions: [hardware, software, budget, repeat count, aggregation method]

## Main results
[Table/figure: all baselines + variation; conditions in the table header or figure caption; absolute and relative differences in the text]

## Variation, slices, and robustness
[Confidence intervals/repeated runs; slices by task, language, length, etc.; outliers and missing data; A/B or ablations]

## Failure cases and costs
[Concrete failures; cost/latency/safety costs; conclusions this evaluation cannot support]

## Conclusions and recommendations
[Direct answers to the question/decision; boundaries of applicability; next validation steps]

## Reproduction
[Code, data, prompts, scorers, logs, container/environment; license and access methods]
```

**Common mistakes**: treating a leaderboard as a conclusion; reporting only the mean; omitting prompt and scoring details; labeling incomplete columns as "best"; mixing internal self-test scores with official third-party scores.

### E. Incident postmortem / incident report

```markdown
# [Incident name] postmortem: [scope of impact + date]

## Summary
[What happened, who was affected and for how long, current status; 2–4 sentences]

## Impact
[User/data/system/financial impact; distinguish measured values from estimates]

## Timeline
[Time (time zone) | event/action/source of evidence; keep only nodes in the causal chain of impact]

## Causal chain and contributing factors
[Trigger → direct cause → amplifying factors → why it was not detected or prevented earlier]
[Evidence: logs, metrics, changes, configuration; avoid blaming individuals]

## Response and recovery
[Detection, containment, recovery, communication; which actions worked and which did not]

## Fixes and verification
[Fixes shipped, regression/drill results, items still open with owner/due date]

## Remaining risks and lessons
[Risks that remain, monitoring/playbook improvements, transferable principles]
```

**Common mistakes**: a timeline with no causality; writing the root cause as "human error"; claiming a fix before it is verified; hiding data loss or uncertainty about the scope of impact.

### F. README / model card

```markdown
# [Project/model name]: [one-line positioning or the most informative result]

[One line of links: code, paper/report, weights, license, feedback channel]
[One sentence: what this is, who it is for, current version and date]

## Quick start
[Prerequisites, hardware/system requirements; install commands with pinned versions; minimal runnable example; expected output]

## Key capabilities and evidence
[2–4 core results/capabilities, with conditions or basis; link the full report; do not rely on screenshots alone]

## Use cases and known limitations
[Who it is for, who it is not for, known pitfalls, compatibility/rollback, last updated date]

## Model/configuration (model card)
[Parameters, context, precision, versions/variants, license scope]

## Citation and feedback
[Citation format, issue/contact channel, contribution guide]
```

**README / model card check**: Do the quickstart commands run as copied? Are versions pinned? Are weights, license, and citation complete? Are known pitfalls and rollback documented? Is the last updated date visible?

**Common mistakes**: only install commands; unpinned versions; missing license/citation; a model card written as a marketing page; best practices scattered across images; no known limitations.

## 3. Evidence ledger

Build it during outlining and clear all P0 items before release. Keep the table in the writing repository or document; it does not need to be published with the article.

| ID | Claim (verbatim from the title/abstract/conclusion) | Claim level | Evidence and source | Conditions/sample/baseline | Variation/uncertainty | Location in text | Status |
|---|---|---|---|---|---|---|---|
| C1 | [A sentence that can be challenged] | Measured/Observed/Cited/Inferred/Opinion/Forecast | [raw data, logs, report Figure X, link] | [hardware, data version, n, metric definition] | [CI/repeat count/not reported] | [H2-1 / Figure 2] | Verified/To add/Delete |
| C2 |  |  |  |  |  |  |  |

Filling rules:

- Every number, superlative, causal claim, and comparative claim in the title, lede, key takeaways, abstract, and conclusion gets its own row; other key numbers in the body are also logged or covered by a stated sampling scope. Sentences supported by the same evidence may share an ID.
- The evidence column must link to actual material; "team experience" and "common knowledge" can support only observation or opinion, not measurement.
- Write "not reported" explicitly; "no data" is not grounds for a P0 exemption — it is grounds to downgrade the claim or add evidence.
- Resolve any C row you cannot fill before the first draft: run the experiment, check the original source, narrow the claim, or delete it.

## 4. Figure and table caption templates

**Figure caption (recommended)**

```text
Figure N | [Metric, unit/direction] of [compared objects] under [conditions/dataset/hardware].
[Encoding/how to read: what bars/lines/colors/error bars represent].
[One-sentence conclusion: for example, "The new approach is lower on P95; the P50 difference is within run-to-run variation"].
Source: [data/experiment ID/repository link]; N=[repeat count/sample size].
```

Unacceptable: "Figure 3: Performance comparison chart."  
Acceptable: "Figure 3 | P50/P95 first-token latency of two caching strategies at 32 concurrent requests and 8K context (lower is better). Bar height is the median of 5 runs; error bars are min–max. Block-wise reuse reduced P95 from 2.9 s to 1.7 s; the P50 difference is within run-to-run variation. Data: `bench/cache-8k`, N=5."

**Table caption (recommended)**

```text
Table N | [Metric] on [conditions/dataset] (unit, ↑/↓ direction). Baseline is [name + version]; [bolding rule].
N/A = not reported. Source: [...].
```

**Table self-check**: Headers have units and direction; the baseline is listed; sample size/conditions are traceable; bold does not extend beyond comparable columns; "better" numbers are not selectively missing.

## 5. Common sentence patterns

Replace the bracketed content with real information; delete anything you do not have.

- **Result sentence**: `Under [load/hardware/data version], [metric] changes from [A] to [B] ([X times the baseline / a relative reduction of Y%]); against [baseline + version], [median/mean] and [variation] over [N] runs.`
- **Mechanism sentence**: `[Problem] is caused by [mechanism]. We [action], moving [object] from [old behavior] to [new behavior]; the cost is [extra cost/limitation].`
- **Contribution sentence**: `We [propose/implement/measure] [specific method/system/phenomenon] and compare it with [baseline] under [conditions]; the main result is [number with conditions].`
- **Related-work sentence**: `[Method X] uses [means] to solve [problem], but under [conditions] it [specific limitation]. We instead [different approach], so [verifiable difference].`
- **Limitation sentence**: `Results are validated only under [scope/scale]; [untested variable] could change [conclusion]; [failure/reduced gain] is known under [scenario].`
- **Inference sentence**: `One possible explanation is [mechanism]; the evidence for it is [phenomenon], but [competing explanation/untested validation] may still hold.`
- **Action sentence**: `As of [date], [artifact] is at [link] under [license]; using it requires [prerequisite], and known limitations are [limitations].`

**Use with caution**: `industry first`, `completely solves`, `significantly improves`, `far ahead in performance`, `well known`, `it is worth noting that`, `it is easy to see that`, `in summary`, `the future is promising`. None are banned forever, but every use must let you point immediately to its evidence or function; if you cannot, delete it.

## 6. Reverse outline table

When self-editing, fill this in by H2/paragraph to "extract" the argument from the text and check it:

| Location | Topic sentence of the paragraph/section (verbatim or paraphrased) | Which claim it supports (C ID) | Evidence/example | What is lost if deleted | Action |
|---|---|---|---|---|---|
| Lede |  |  |  |  | Keep/Merge/Delete |
| H2-1, paragraph 1 |  |  |  |  |  |
| H2-1, paragraph 2 |  |  |  |  |  |

If the topic sentence reads only as "introduces the background" or "describes the implementation", the paragraph has no restatable judgment and needs to be rewritten or demoted to a transition. If deleting a paragraph loses no fact, condition, cause, boundary, or actionable information, delete it.

## 7. Cold-read record table

Filled in by a target reader who was not involved in writing, after reading the piece once:

| Question | Reader's answer | Pass? | Where to revise |
|---|---|---|---|
| State the argument in one sentence |  | Yes/No |  |
| The two most critical pieces of evidence and their conditions |  | Yes/No |  |
| One limitation or unverified point |  | Yes/No |  |
| An action the reader can take after reading / an access entry point |  | Yes/No |  |
| Where you lost focus, doubted, or re-read |  | — |  |

Do not explain before the reader answers; where the reader answers wrong, it is a problem with the text, not the reader. After revising, retest with a different reader or after an interval.

## 8. Delivery information header (check before release)

```text
Title:
Subtitle/lede:
Author/team + affiliation:
Publication date: YYYY-MM-DD
Version/scope: [model/software/data version; as-of date for volatile information]
License/citation:
Code/data/model entry points:
Corrections/feedback channel:
Disclosures: [funding, conflicts of interest, AI involvement, other]
```
