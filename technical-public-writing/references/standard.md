# Technical Public Writing Standard v1.0

Published: 2026-12-20  
Applies to: Technical articles, engineering deep dives, model/system/algorithm technical reports, release notes, READMEs/model cards, evaluation reports, and benchmark reports published outside the organization or across teams.  
Basis: Public technical writing practice, general editorial conventions, and case study methods; this standard retains only transferable, generic rules.

> Priority: **factual accuracy > completeness of argument > reader comprehension > concision > consistency of style**. When rules conflict, the earlier one takes precedence.  
> Normative terms: **must / must not** are mandatory requirements; **should / should not** are default practices, and deviations should be justified during review; **may** is optional.  
> Review levels (P0/P1/P2) are assigned by the consequences of a violated clause and its impact on readers; the sole grading table is in §7.2. You must not assign P0 merely because a sentence uses “must,” nor ignore a sentence because it uses “should.” Release conditions are in §8.2.  
>
> The rules in this document are numbered for reference in review forms and templates; the numbers do not imply that they must be followed in order.
>
> Project names and numbers that appear in this document (such as “32 concurrent requests, P95 reduced by 41%”) are fictional examples, used only to demonstrate writing style, not actual measurement results.

## 0. Scope

This standard governs public documents that enable a reader outside the project to understand a piece of technical work, judge its credibility, and decide whether to adopt it or pursue further research. It does not replace API references, introductory tutorials, or internal decision records: API references prioritize lookup efficiency, tutorials prioritize task completion, and internal RFCs prioritize decisions and constraints. They may borrow from this standard but need not adopt its public narrative structure.

Documents may be written in Chinese, English, or both; this standard is based primarily on Chinese technical writing and also applies to English versions. Bilingual versions must be equivalent in facts, numbers, conditions, limitations, and versions, and must link to the same primary data; do not tell two different versions of the story in two languages.

## 1. Document Contract

Before drafting an outline, write a document contract of no more than seven lines. It is the basis for acceptance during writing and review and need not be printed verbatim in the body; readers should be able to obtain equivalent content from the title, opening, abstract, byline, and end matter.

```text
Readers and scenario: Who reads it, at what moment, with what question; what prior knowledge they have.
Central claim: One sentence stating what judgment the document wants readers to believe or take away.
After reading, readers should be able to: understand X, decide Y, and reproduce or use Z.
Core evidence: Which measurements, code, data, or primary sources support the central claim.
Genre and boundaries: Article type, what is not covered, what is unverified.
Version and scope: Model/system version, dataset or evaluation-set version, time period of applicability.
Byline and accountability: Author/team, contact or correction channel, required disclosure of interests and AI use.
```

1.1 You must identify **one primary audience** and one concrete reading scenario. You must not substitute “all developers” or “anyone interested in AI.” Secondary audiences are served by the abstract, appendix, and links; do not adjust the tone for everyone at once.
1.2 You must write the **central claim** as a complete judgment that can be challenged and supported or refuted by evidence—for example, “At 32 concurrent requests and an 8K context, block-wise KV reuse reduced P95 first-token latency by 41%,” not “an introduction to KV cache optimization.” Descriptive documents must also state why they are worth reading and what the reader will know afterward.
1.3 You must state the **observable outcome** after reading: being able to explain a mechanism, make a trade-off, reproduce a result, or correctly use a capability. A document without a reader outcome is usually just a work log.
1.4 You must select a genre and organize the content according to the genre contracts in Section 3. Genre is not decoration: reports, blog posts, and release notes differ in evidence density, trade-off narrative, and action entry points.
1.5 You must state **version and time boundaries**. Volatile information such as the applicable model, software version, dataset, hardware, evaluation date, or price must be placed near the point of use or on a durably locatable version page. You must not let readers mistake numbers from an old version for current facts.
1.6 You must provide a **byline and correction path**. Personal opinions must be attributed to the individual and marked as not representing the affiliated organization; organizational documents must be signed by the team or a person in charge. Interests that could change readers' judgment—co-authorship, funding, commercial interests, and customer relationships—must be disclosed. Disclose AI involvement according to applicable policy; when no explicit policy exists, it is recommended to add one sentence at the end stating the scope of AI assistance and responsibility for human verification, but this is not a release blocker.

## 2. Evidence and Claims

### 2.1 Distinguish Claim Levels

Every key sentence can be only one of the following, and authors must know which one it is:

| Level | Meaning | Writing requirement |
|---|---|---|
| Measured | Data obtained by this project under explicit conditions | Give the conditions, method, sample size, aggregation method, and variation |
| Observed | Phenomena or cases seen in production | State the observation window, order of magnitude, and whether the finding generalizes |
| Cited | From locatable primary public sources | Link to the original nearby, paraphrase accurately, and do not alter conditions |
| Inferred | Explanations derived from evidence | Use “may” or “one explanation is,” and give competing explanations or a way to verify |
| Opinion | The author's value judgment or choice | Make the subject “we” or “I think” explicit; do not disguise it as fact |
| Forecast | Estimates of future effects, prices, or behavior | State the assumptions, time horizon, and uncertainty |

You must not present inference as measurement, opinion as consensus, or forecast as commitment. You must not attribute to a cited source an experiment it did not perform.

### 2.2 Maintain an Evidence Ledger

Before drafting, you must establish one evidence-ledger row for **every number, superlative, causal claim, and comparative claim in the title, lede, abstract/key takeaways, and conclusion**; other key numbers in the body should also have corresponding rows, with at least sample-based spot checks and the coverage noted in the ledger. For the template, see [templates.md](templates.md#3-evidence-ledger). Each row must contain at least: claim, claim level, evidence/source, conditions and sample, known uncertainty, and where it appears in the body. Use the ledger, not memory, as the reference for review and revision.

A key claim without evidence has only two paths: add evidence, or downgrade/delete it. You must not write conclusions first and then look for citations; you must not substitute “industry insiders believe” or “public materials show” for a locatable source.

### 2.3 Sources and Citations

2.3.1 Source priority: this project's primary data and code > primary public documentation (papers, official reports, official repositories, official documentation, model cards) > secondary analyses with named authors and methods. When primary materials are unavailable, secondary sources may be used only for background and must not independently support technical facts.

2.3.2 You must read the original source; you must not read only search snippets or paraphrases. Links should point to a specific page, version, section, or commit; when links may drift, record the access date or an archived URL. Cite key judgments nearby—at the end of the sentence or paragraph is fine; do not just pile up “references” at the end.

2.3.3 Quotations must be verbatim and accurate; translated quotations must be marked “translated.” Paraphrases must not alter the original author's qualifiers, conditions, negations, or attributions. A source supports only what it actually supports. You must not fabricate, splice, or use AI to generate references.

2.3.4 The reference list at the end must list only materials that are actually cited in the body and are locatable. Citation count and authority are not decoration; every citation should be able to answer “which sentence does it support?”

### 2.4 Numbers, Performance, and Comparisons

2.4.1 Numbers must be restatable as: **under what conditions, against what baseline, measuring what metric, yielding what value, and with how much variation**. Prefer absolute values and relative changes together—for example, “P50 first-token latency fell from 1.80 s to 0.61 s (34% of baseline),” not just “a 3× improvement.”

2.4.2 You must avoid ambiguity in “times.” Write “X times the baseline,” “X% lower than the baseline,” or “changed from A to B”; do not write a bare “reduced/increased by X times.” Distinguish percentages from percentage points: going from 55% to 58% is an increase of 3 percentage points, not 3%.

2.4.3 You must state the conditions that could change the conclusion: hardware, software/driver version, model and precision, dataset or evaluation-set version, context/batch size/concurrency, sampling parameters, prompts or tools, whether warm-up was performed, and timing boundaries. Performance results must at least give the number of repetitions or uncertainty; where that is not possible, explicitly write “variance not reported / single run” and explain how it affects confidence in the conclusion. **Condition package = these details are given, or it is explicitly stated that they were not collected/not reported; concealing what is missing is what makes it incomplete.**

2.4.4 Comparisons must be under like conditions. Baselines must have a name and version; use the same hardware, data, parameters, prompts, and evaluation procedure. Where that is not possible, explicitly write “official reported value under non-equivalent conditions, for order-of-magnitude reference only,” and you must not draw ranking conclusions from such numbers.

2.4.5 “Highest/best/first/only/leading” must be qualified by scope, metric, and time, and supported by evidence. When a title uses “highest,” the body must also give the typical value, full range, or worst case; you must not show only the most favorable subset. When comparing scores across tables, remind readers that the scores are not directly comparable.

2.4.6 For third-party numbers, if you cite a vendor report, label them “official reported value”; if you rerun the test yourself, explain the difference from the original report. You must not mix vendor self-measurements and your own reruns in the same column without explanation.

2.4.7 Precision must be commensurate with the evidence. Do not write three decimal places when the sample is very small; when uncertain, keep the interval or write an approximate value. The same number must be consistent across all body text, tables, and figures.

### 2.5 Causality, Limitations, and Uncertainty

2.5.1 Use “causes,” “because,” or “thereby” only when supported by design, controls, or mechanistic evidence. For correlational results, use “is consistent with,” “may come from,” or “one explanation of ours is.” A phenomenon that follows another in time is not causal evidence.

2.5.2 Documents with experimental or performance claims must state **limitations and unverified scope** in the body or in a prominent place immediately adjacent to the evidence: applicable hardware/scale/workload, known failure modes, unmeasured costs and risks, known biases in the data or method, and “what results would change our conclusion.” Detailed records may go in an appendix, but the body/abstract must contain a findable limitation or a pointer back to one; limitations must not appear only in a legal disclaimer or appendix, nor be stated only as “shortcomings remain.”

2.5.3 You must not hide negative results that would change readers' decisions. Negative results, performance regression ranges, and failure cases are part of the conclusion; if none were actually found, state the scope checked and what is not guaranteed.

2.5.4 You must disclose, at the beginning or end of the document, interests that could affect judgment, data availability, code/weight licenses, and reproduction entry points. When disclosure is not possible, explain why instead of pretending there is nothing to disclose.

## 3. Structure and Narrative

### 3.1 A Single Narrative Line

The main line of a public technical document is: **problem and stakes → constraints and trade-offs → approach and rationale → evidence and conditions → boundaries and failures → what the reader can do**. Paper-style reports add “related work” and “implementation details” to the middle; engineering blog posts put “key decisions and costs” at the center; release notes move “changes, evidence, and availability” to the front.

An “inverted opening” applies to every genre: first tell the reader **what concrete problem we faced, what result we obtained, and why it matters to them**, then expand the background. You must not open with “With the rapid development of…” or organizational history.

### 3.2 Title, Opening, and Key Takeaways

3.2.1 The title must let the target reader judge “this is relevant to me.” Use “object + specific angle/result,” for example, “Reusing KV in 64-token blocks: P95 latency drops 41% at 32 concurrent requests.” Avoid empty metaphors, suspense, and unverifiable superlatives. Subtitles may add conditions, methods, or reader benefits.

3.2.2 The opening (the first 150–300 Chinese characters after the title, or about 100 English words) must contain: a concrete situation or tension, the document's central result or judgment, and why the reader should keep reading. In technical reports, the abstract performs this role; in engineering blog posts, a 2–4 paragraph lede may perform it.

3.2.3 Abstract and contribution list for technical reports:
- An abstract is recommended to be 150–250 words or 250–450 Chinese characters, in this order: **background/gap (1–2 sentences) → method/key mechanism (1–2 sentences) → core result with conditions (1–2 sentences) → significance/applicability/limitations (1 sentence)**.
- Contributions should be 3–4 concrete, verifiable statements, each answering “what did we propose/implement/measure, and what did that yield?” Do not write “We propose a novel framework.”
- The abstract must be readable on its own, without depending on figure numbers in the body, and must not cite numbers that do not appear in the body.

3.2.4 Key takeaways (TL;DR / main conclusions):
- 3–5 items, each a **complete judgment**, preferably with a number, condition, or consequence; do not write “This article will introduce…”.
- Key takeaways are not a suspense teaser. Do not write “the last point is the most important”; each item should stand on its own.
- When both a lede and key takeaways are present, the lede provides context and promise, and the takeaways give the judgments; the same sentence must not be repeated in both places.
- The abstract, key takeaways, lede, and conclusion must agree completely on claims, numbers, and qualifiers. They should be rewritten once the body is complete.

### 3.3 Heading Hierarchy and Sections

3.3.1 Headings at every level should be specific, searchable, and as parallel as possible among peers. Prefer “noun phrase + qualifier” or “an answerable judgment/question”; avoid only “Background,” “Approach,” “Experiments,” or “Summary.” A question-style heading must be answered directly in the first paragraph; it must not be deferred to the end.

3.3.2 You must pass the **headings-only test**: reading only the main title and H2s (plus H3s when needed) should reconstruct the argument “problem → approach → evidence → boundaries → action,” not merely produce a topic outline. If the test fails, revise the structure before adding body text.

3.3.3 The first paragraph of each section must state what the section resolves or proves; the last paragraph must state what it means or transition naturally to the next section. Each section must leave at least one restatable judgment. Pure background sections must be short and serve the constraints that follow.

3.3.4 Each explanation gets only one home: write the detailed principle or complete argument only once; elsewhere keep only the conclusions readers need at that point and links, avoiding restatement in other words. However, necessary conditions, failure consequences, and limitations that change how something is used should be repeated in place where it is used; a link alone is not enough.

3.3.5 The main text carries the argument; appendices carry full configurations, complete tables, derivations, and reproduction details. Do not turn the main text into a configuration list or a day-by-day log; a selective causal sequence of experiments is appropriate when it explains the final engineering decisions. Do not push limitations and conditions into footnotes just to keep it short. Heading levels must not exceed three; for complex hierarchies, use introductory paragraphs instead of deeper numbering.

### 3.4 Ending

The conclusion only closes what has been proven; it must not introduce new data or claims. It should leave the reader with a concrete landing point: an action they can take, a clear limitation, a next validation step, or an entry point for obtaining code/weights. You must not replace the conclusion with “the future is promising,” “this is of great significance,” or “let us look forward to it together.”

### 3.5 Genre Contracts

| Genre | Question the reader needs answered | Default skeleton | Evidence focus | Common failure |
|---|---|---|---|---|
| Engineering deep dive / technical blog | “What constraints did they face, why did they do it this way, and can I learn from it?” | Lede → key takeaways → problem and constraints → design overview → key decisions (alternatives/choice/rationale/cost) → results → failures and boundaries → adoption/access | Decision comparisons, before/after data, cases, architecture diagrams | Reads like a development diary; details before the problem; describes only the approach, not alternatives and costs |
| Engineering exploration report | “What problem prompted the work, what did the experiments reveal, and why was this solution retained?” | Concrete problem and baseline → relevant attempted approaches → evidence and counterexamples → retained/rejected paths and fallback → verification and untested boundaries | Versioned baselines, original experiment conditions, negative or inconclusive results, explicit final decisions | A changelog; retrospective certainty invented after the fact; presenting a promising prototype as shipped; claiming system gains from an isolated metric |
| Technical report / paper | “What is the mechanism, does the evidence support it, and where are the boundaries?” | Title/authors/date → abstract → 1 Introduction (problem, gap, contributions) → 2 Background and related work → 3 Method → 4 Implementation/training → 5 Evaluation (setup, main results, ablations, analysis) → 6 Limitations and safety → 7 Conclusion → References/appendix | Explicit assumptions, complete setup, main tables, ablations, errors, reproduction | Vague contributions; reporting only the best results; no controls; related work merely listed without positioning |
| Release notes / launch blog post | “What shipped, why does it matter to me, how do I use it, and what does it cost?” | One-sentence change → lede → change highlights → key evidence → availability and usage → migration/known issues → entry point to the full report | Changes relative to the previous version, available paths, known differences | Forcing a paper structure; only marketing adjectives; no upgrade, compatibility, or limitation information |
| Evaluation / benchmark report | “What was tested, how, and where do the conclusions generalize?” | Problem and decisions → protocol (tasks, data, baselines, metrics, scoring, compute) → main results → variation/slices → failure cases → interpretation and recommendations → reproduction entry point | Protocol, controls, uncertainty, slices, and contamination control | Leaderboard table dumps; reporting only means; not stating prompts/scoring; treating synthetic tasks as real capability |
| Incident postmortem / incident report | “What happened, why, and how do we prevent it from happening again?” | Impact and timeline → evidence and causal chain → problems in detection/response → remediation → verification → residual risk | Verifiable logs, metrics, timelines, and causal evidence | Timeline without causation; blaming individuals; unverified fixes; hiding remaining risks |
| README / model card | “What is this, how do I run it, what are the pitfalls, and what is the license?” | One-sentence positioning → key features/results and conditions → minimal quickstart (pinned versions) → intended use/known limitations → weights/license/citation/feedback | Copyable commands, pinned versions, known pitfalls, license and access entry points | Only install commands; unpinned versions; missing license/citation; writing the model card like a marketing page |

Release notes may be short, but they must still contain the four elements “change—evidence—availability—limitations”; do not cut limitations just to be short. An evaluation report that supports a launch must still present the protocol before the rankings.

**Choose by genre; do not fill every slot mechanically**: engineering deep dives and technical reports should present at least one reasonable alternative and the trade-off; for release notes, READMEs/model cards, and incident postmortems, apply these elements as relevant. When there is no controlled experiment, write an “observational” statement: state the observation window, sample/denominator, and counterexamples, and avoid causal wording; do not demand fabricated baselines, experiments, or variation, and do not require a primary figure, but you must not package observations as controlled results.

## 4. Paragraphs, Sentences, and Terminology

### 4.1 Paragraphs

4.1.1 A paragraph does one thing only: states a judgment, gives evidence, explains a mechanism, or specifies a boundary. The opening of a paragraph should carry its topic sentence; if deleting the first sentence does not affect the reader, it is usually not the topic sentence. Paragraphs are usually 3–6 sentences; split where the level of argument changes, not mechanically by word count.

4.1.2 Sentences follow “old information → new information”: first pick up an object the reader already knows, then give the new conclusion. Connectors must express real relationships (cause, contrast, consequence, concession); do not use “first/second/finally” to mask relationships, or chain “in addition / meanwhile / also.”

4.1.3 You must run the **reverse-outline test**: extract one topic sentence from each paragraph and read them in order; they should constitute the document's argument. If you cannot extract one, or the extracted sentences are only topic words, the paragraph's structure is unclear.

### 4.2 Sentences and Verbs

4.2.1 Where possible, sentence subjects should be people or systems that can act, and predicates should be concrete verbs. Use nominalizations such as “performed optimization,” “achieved improvement,” or “completed construction” sparingly; write directly, “reduced latency from A to B,” “reused the cache in blocks.”

4.2.2 Prefer the active voice; use the passive only when the agent is unknown or unimportant. Do not chain passive sentences or “by means of …” constructions.

4.2.3 Split a sentence when it carries two or more causal relationships, conditions, or turns. Long sentences may exist, but every layer of clause must add information. Do not use long parentheticals to add key conditions; put conditions in the main clause.

4.2.4 Delete elements that add no information: narration of the writing process (“Next, let's look at…,” “As mentioned earlier”), empty transitions (“It is worth noting that,” “It is not hard to see,” “In summary”), unsupported intensifiers (“revolutionary,” “disruptive,” “ultimate,” “powerful,” “perfect”), repetitive summaries, and decorative metaphors. When a technical judgment needs precision, prefer plain qualifiers.

4.2.5 Use rhetorical contrast with caution. Use “not A, but B” only to correct a genuine misunderstanding, and do not use it repeatedly; use “not only… but also…” only when both parts add new information. You must not use “not… but…” in place of evidence.

4.2.6 At the end of each paragraph or section, ask “So what?”: does it change the reader's understanding, decision, or action? If not, delete it or merge it into a paragraph that reaches a conclusion.

### 4.3 Terminology, Modality, and Precision

4.3.1 Use one name for one concept. When writing in Chinese, give the localized term, the original term, and the abbreviation on first use; thereafter use one form consistently. Do not alternate among a localized term, the original term, and a third synonym. Avoid obscure abbreviations in titles and ledes unless necessary.

4.3.2 Uncommon terms, internal project codenames, and self-coined metrics must be defined at first use: what it refers to, what it consists of, and why it is needed; give an actionable example. Definitions must not be circular, and readers must not have to wait until the appendix to understand the main text.

4.3.3 Modality and quantifiers must be accurate: must, can only, may, usually, and only when each carry different commitments. “Significant” must either have a statistical test or be explicitly described as an engineering-significant change; “all,” “never,” “only,” and “first” must be scope-qualified. Without evidence, do not use “obviously,” “as everyone knows,” or “it must be.”

4.3.4 When cutting, preserve the complete proposition first. Before compressing, extract from each relevant clause: **actor, action, condition/timing, modality (must/may/never), negation and exceptions, ownership/side effects, and failures/consequences**. These facts must still hold after words are removed; a rewrite that is merely shorter but drops a condition or exception is a regression.

4.3.5 Terminological accuracy takes precedence over colloquial fluency. Use terms such as “model output,” “weights,” “quantization,” “evaluation set,” “throughput,” and “latency” according to their domain definitions; do not use “effect” or “performance” to cover multiple metrics vaguely. When needed, give the metric's English name or unit in parentheses.

### 4.4 Tone and Perspective

4.4.1 Use “we” to own the team's design choices, observations, and responsibility; use “this document” to refer to the document itself; do not present personal opinions as “the industry generally believes,” or speculation as “industry consensus.”

4.4.2 Technical blog posts may be conversational, but must not substitute internet memes, aggressive language, or exaggerated rhetoric for argument. Formal reports use a neutral, verifiable tone. Release notes may be more direct, but must still remove unsupported “strongest,” “crushing,” and “far ahead” claims.

4.4.3 You must not talk down to readers (“even beginners can understand,” “it's very simple”), and you must not fabricate shared experiences. When readers do not understand, lower the barrier with definitions, examples, and structure—not by lowering precision.

4.4.4 For an exploration report, let a specific measurement, observation, or constraint motivate each transition. Use direct engineering language; remove decorative contrast, generic summaries, and stock transitions rather than replacing them with different stock phrases. Distinguish confirmed reasons from retrospective inference. Keep the original version boundary when revising an existing public report; subsequent maintenance belongs in a separate update unless the author requests otherwise. When writing in Chinese, use idiomatic, concrete sentences and preserve exact engineering terms and code identifiers; avoid translationese and unnecessary rhetorical questions. First-person wording must reflect the author's real work, not invented experience.

### 4.5 Chinese Typography and Formatting Conventions

4.5.1 Use one style consistently within a sentence: full-width punctuation for Chinese, and half-width punctuation for code, paths, URLs, numbers, and English terms; consistently insert one half-width space between Chinese and English/numbers (unless brand guidelines require otherwise). Put a space between numbers and SI units (such as `260 ms`, `24 GB`), and keep the percent sign attached to the number (`39.2%`); be consistent throughout and do not mix styles.

4.5.2 Use inline code for code identifiers, commands, field names, and file names; preserve official capitalization and spelling (such as vLLM, TensorRT-LLM, MoE). Do not rewrite product names, method names, or metric names just to make the Chinese read more smoothly.

4.5.3 Use bold only for key judgments, key terms, or cue words for procedural steps; do not bold entire paragraphs. Use italics only for foreign terms on first use or to emphasize variables. Formal reports must not use emoji; if release notes use them, follow brand style, and they must not carry key information.

4.5.4 Use lists for genuinely parallel items, steps, or options; continuous argument should not be broken into a wall of bullet points. Each list item should be a complete sentence or a parallel phrase, with a consistent format across items.

## 5. Figures, Tables, Code, and Equations

5.1 Every visual element must have a clear job: explain a mechanism, present a set of evidence, or help readers look something up. You must not pad length with decorative images, irrelevant illustrations, or duplicate tables. When a document has mechanistic, experimental, performance, or comparative claims that suit visual presentation, the main text should include a **primary figure or table** that can independently explain the core mechanism or core result; short release notes, timeline-only postmortems, and similar documents may be exempt (a clear table also suffices).

5.2 Figures must be referenced and explained in the body. The text must state “what to look at in the figure and what it shows”; do not just include a figure or write “as shown in the figure.” Objects, abbreviations, colors, and arrow meanings in the figure must match the body text.

5.3 Figure captions must be self-contained: **Figure N | under what conditions, showing what objects and metrics; how to read it; a one-sentence conclusion or source**. Do not write only “Architecture diagram” or “Performance comparison.” A caption must let a reader who looks only at the figure understand the conclusion without overstating it.

5.4 Chart choice: use line charts for trends, bar/dot charts for categorical comparisons, box/violin/scatter plots for distributions, and stacked charts for composition; use pie charts sparingly. Bar chart vertical axes should start at 0 as a rule; if truncated, the truncation must be clearly marked and the reason explained. Do not use dual vertical axes, 3D effects, or area exaggeration. Use colorblind-friendly colors and do not encode information by color alone; when a baseline exists, make it clearly distinguishable. Provide alternative text, ensure information is not conveyed by color alone, and keep charts readable on narrow screens and in print.

5.5 Use tables for precise comparison or lookup; do not use tables to repeat the same data already clearly shown in a figure. Headers in tables that involve numeric values must include units and optimization direction (such as “lower is better”); include baselines and sample sizes; use the same number of decimal places within a column; write “—/not reported” for empty values and add a note. Bold “best” only for comparisons with consistent conditions and complete data; do not use highlighting to mask missing baselines.

5.6 Code examples must be runnable or explicitly labeled as pseudocode. Give the environment/version, inputs, and outputs; commands must be copyable; remove all secrets. Keep the minimum code needed to solve the problem; mark omissions with a comment stating what was omitted. Comments explain reasons and constraints, not restate the code. Run the code yourself before publishing, or state that it was not run and why; link to the complete repository.

5.7 For equations, give intuition first, then define the symbols: define every variable, subscript/superscript, unit, assumption, and applicable condition. Do not pile derivations into the main text; put full derivations in an appendix. Explain in plain language what the equation predicts.

5.8 All numbers in figures, tables, body text, the abstract, key takeaways, and code comments must be cross-checked. Label figure/table sources, data availability, and licenses; reproduced figures must credit the source and license, and you must not remove watermarks or alter data.

## 6. AI Assistance and Author Accountability

6.1 AI may be used to: search and compare materials, organize notes, propose structures and counterarguments, rewrite according to rules, check numbers and terminology for consistency, translate drafts, and generate checklists. Generative tools are not evidence sources.

6.2 You must not let AI generate or fill in nonexistent citations, experiments, data, user cases, customer testimonials, or author experiences. You must not input unpublished code, customer data, evaluation sets, or security details into unapproved tools. Confirm the license before using external figures, code, or text.

6.3 **The author is responsible for every word.** Authors must: determine the central claim and judgments; read the primary source for every key claim; personally verify every headline number, figure, table, and quotation; be able to explain why certain baselines or cases were excluded; and read the entire draft and revise it before release. You must not use “AI wrote it” as an explanation for errors, exaggeration, or infringement.

6.4 It is recommended to keep the evidence ledger, data snapshots/versions, and key computations; treat AI-generated text as a draft to be verified, and do not treat “looks reasonable” as verification. The final draft should undergo human fact-checking, the reverse-outline test, and the cold-read test.

6.5 AI disclosure follows organizational, conference, or platform policy; if AI materially contributes to drafting the body text, generating figures or tables, or translation, state the tools, their use, and the scope of human verification when policy requires it. When no explicit policy exists, it is recommended to add one sentence at the end stating the scope of AI assistance and responsibility for human verification, but this is not a release blocker. You must not use AI to fabricate author experience, experimental processes, or “lessons from the trenches.”

6.6 Common AI distortion signals must be removed: citations that look properly formatted but cannot be opened or are unrelated to the sentence; numbers that are suspiciously tidy and unsourced; generic industry openings and “the future is promising” endings; sections with identical structures; abundant “not only… but also…” constructions with no concrete referents; inference written as conclusion; and several paragraphs repeating the same judgment.

## 7. Workflow, Review, and Release

### 7.1 Workflow

1. **Contract**: Complete Section 1. Without a primary audience, central claim, and boundaries, do not proceed to an outline.
2. **Evidence**: Build the ledger; first resolve evidence gaps that would block release; list unverified assumptions and the experiments or checks still needed.
3. **Outline**: Write the H2/H3 headings and one sentence per section stating “what this section will prove”; run the headings-only test. Draft the abstract, key takeaways, and conclusion provisionally as promises to be fulfilled.
4. **Draft**: Develop along “problem → approach and rationale → evidence → boundaries → action.” Write the method and results first, then go back and rewrite the lede, abstract, and key takeaways so that they fulfill promises rather than make wishes. Delete promises unsupported by evidence.
5. **Self-revision**: In order: reverse outline (structure) → paragraph-by-paragraph argument → sentence-by-sentence redundancy and modality → terminology and formatting → figures/tables and code → citations and links. Do not polish word by word before the structure is settled.
6. **Independent review**: Complete technical review and a cold read by risk tier under §7.3; record and fix issues by P0/P1/P2. When a small team cannot do this, record the exemption rationale and alternative checks, and have the person in charge accept them in writing; AI cannot serve as a “target reader outside the project.”
7. **Release**: Confirm byline, date, version, license, disclosures, links, and access methods; complete the privacy, security, legal, and brand checks required by the organization; preserve reproducible assets. For major updates, write an update log; do not silently change conclusions.

**Review tasks do not restart the drafting workflow**: first confirm the manuscript version/scope, audience/channel, authorization (review only or permission to edit), and materials (contract, ledger, raw data, source code, links); missing materials are recorded as gaps—do not guess on the author's behalf. Extract 5–10 headline claims from the title, abstract/key takeaways, figures/tables, and conclusion; prioritize checking the 5 highest-risk items back against the tables, figures, and original sources; record the rest as “not verified”; tailor checklist items by genre. Output an issue list, the verified/unverified scope, material gaps, and a conclusion; do not edit the manuscript without authorization.

### 7.2 Review Levels

- **P0 (release blocker; factual, credibility, or safety consequences)**: A key claim has no evidence or contains a factual error; citations, data, or figures are wrong, or nonexistent sources are cited; a comparison omits a necessary baseline or condition to an extent sufficient to change the conclusion; a figure or table is materially misleading; key limitations or negative results that would change adoption decisions are missing; private information, keys, or unpublished security details are leaked; material is used without a license; readers cannot run the claimed minimal usable workflow by following the document.
- **P1 (must be addressed or accepted in writing; fixable structural or completeness consequences)**: The central claim is unclear or the result is buried in the opening; the argument is hard to reconstruct from headings alone; readers have to guess the core mechanism; comparison or condition disclosure is incomplete but not enough to overturn the conclusion; limitations appear only as a vague disclaimer or are hidden only in an appendix; key numbers lack units or statistical definitions, though “not collected” has been declared; paragraphs repeat or are severely overlong; readers have difficulty finding access or reproduction entry points.
- **P2 (optional polish)**: Wording, punctuation, bolding, layout, minor heading adjustments, sentence rhythm.

Review comments should include: location, the observed problem, why it affects readers, and the suggested direction for revision. The author decides the specific fix; you must not substitute “polish it a bit more” for an actionable judgment.

### 7.3 Cold-Read Test

Find a target reader outside the project. They read the document once, then answer:

1. State the document's argument in one sentence;
2. Give the two most critical pieces of evidence supporting it, and state their conditions;
3. Name one limitation or unverified point that the document acknowledges;
4. State what they can do after reading, or how to obtain the code/data;
5. Point out where they lost focus, doubted the text, or had to reread.

If the reader cannot answer any one of the five questions, revise the corresponding part and test again. The author cannot “explain” on the reader's behalf.

**Who conducts it and when an exemption applies**: The cold read is conducted by a **real person** who is a target reader and did not participate in writing; record their role and the date. AI cannot serve as a “target reader outside the project.” By risk tier: reports with performance, safety, external commitments, or benchmark results must have an independent technical review and a real-person cold read; experience-based blog posts or general release notes may accept author self-checks plus a cold read by one colleague who did not participate. When this is objectively impossible, record in the review record “cold read/independent review not completed, exemption rationale, alternative checks,” and have the person in charge accept it in writing; you must not check the box by default.

### 7.4 Release and Maintenance

7.4.1 The following must be present: author/team, publication date, version or scope of applicability, citation format, and correction/contact channel. Where code, weights, or data are involved, give a stable entry point, license, and last-updated date.

7.4.2 The publication date is part of the commitment: models, prices, leaderboards, and dependency versions expire. For time-sensitive content, add “as of YYYY-MM-DD” or link to a version record. You must not silently rewrite published conclusions; substantive corrections must retain a change note.

7.4.3 Long content should be split into interlinked layers: **overview/release note → technical report or deep dive → code/model card/documentation**. Each layer answers a different question and does not duplicate the full text of another; upper layers give conclusions and entry points, and lower layers give mechanisms, conditions, and reproduction details.

## 8. Acceptance

### 8.1 Release Gates (all applicable items must be “yes”; marking non-applicable items N/A counts as passing)

- [ ] The document contract is filled in; the primary audience, central claim, post-reading outcome, and boundaries can each be stated clearly in one sentence.
- [ ] Key claims have reliable evidence and are entered in the ledger: the ledger covers at least the numbers, superlatives, causal and comparative claims in the title, lede, abstract/key takeaways, and conclusion, with conditions and sources.
- [ ] There are no unsupported superlatives, causal sentences, claims of significance, or “first/only/completely solves.”
- [ ] Where there are experimental or performance claims, the setup, baselines, metrics, variation, and limitations are stated; where that is not possible, “variance not reported / single run” is declared.
- [ ] The argument can be reconstructed from headings alone; each section's first paragraph answers the section's question; the ending introduces no new claims.
- [ ] Quotations are accurate, links open and support the corresponding sentences, and image/data/code licenses are clear.
- [ ] Figures and tables are self-contained, explained in the body, and consistent with the numbers in the text; code has been run or is explicitly marked as unverified.
- [ ] Cutting and revision have not lost conditions, exceptions, negations, ownership, or failure consequences.
- [ ] Review and cold read are completed per §7.3, or an exemption is recorded and accepted in writing; all P0 items are closed, and P1 items are fixed or accepted in writing by the person in charge.
- [ ] Byline, date, version, access/reproduction entry points, and correction channel are in place; AI involvement that should be disclosed under applicable policy, and funding/interest relationships that could change judgments, are disclosed; necessary privacy/security/legal/brand checks are complete.

### 8.2 Quality Score (for retrospectives and training; does not replace release gates)

| Dimension | Points | What to look for |
|---|---:|---|
| Evidence and accuracy | 30 | Claims are traceable; numbers have conditions and baselines; comparisons are fair; limitations are honest |
| Argument and structure | 20 | Central claim is clear; headings form the argument; trade-offs and evidence are ordered logically |
| Technical clarity | 20 | Mechanisms are explained well; terminology is consistent; readers can predict system behavior |
| Readability and visuals | 15 | Paragraphs have topic sentences; sentences are clear; figures and tables are self-contained and formatting is consistent |
| Reproducibility and actionability | 10 | Access, use, and reproduction entry points are real and usable; costs and risks are visible |
| Release completeness | 5 | Byline, version, license, disclosures, maintenance, and correction paths |

**Releasable = no P0 + all P1 fixed or accepted in writing by the person in charge + score ≥ 80.** A score of 70–79 requires an improvement plan; a score below 70 calls for restructuring rather than word-by-word polishing. Scores cannot offset any gate.

### 8.3 Ten Self-Questions

1. Can the central claim be refuted by a single piece of evidence? Where is that evidence?
2. Which sentence, if deleted, would cost the reader a fact, condition, or boundary? Which sentence, if deleted, would lose nothing?
3. Which three things can readers restate after reading? In which paragraph does each appear?
4. What supports each of “highest,” “first,” “significant,” “substantial,” and “therefore”?
5. Where are the least favorable results, the untested scope, and failure cases?
6. From the headings and abstract alone, can readers tell “problem–approach–evidence–boundaries–action”?
7. Does every number state its baseline, conditions, and variation? Do the figures agree with the body text?
8. Has every key source been read in the original? Does it really support this sentence?
9. If readers read only the first 30 seconds of the opening, do they take away a credible conclusion or a marketing slogan?
10. Where do readers go next for code, data, the report, or next steps? Are the links live?
