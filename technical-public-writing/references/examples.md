# Revision examples

> **All projects, data, and numbers in this file are fictional. They illustrate writing choices only and must not be cited as facts.**  
> Each example gives a "weak version" first, then a "usable version," and finally explains what changed and why. For the standard's clause numbers, see [standard.md](standard.md).

## 1. Titles: From topic words to "object + specific result/angle"

| Weak | Strong |
|---|---|
| Log sampling optimization in practice | Replace random sampling with failure-signal stratification: severe-issue miss rate falls from 90% to 12% in replay |
| On building a model evaluation system | Evaluation scores rose, but production failures did not fall: tracing an evaluation-set bias |
| System XX architecture evolution | Merge repeated configuration reads into one: startup P95 drops from 840 ms to 310 ms |

What changed: The titles name the object, the change, and a checkable result or tension. If a number holds only under the most favorable conditions, qualify it in the title ("in replay," "in the test environment"). Do not drop the qualifier for clicks and add it back in the body.

## 2. Lede: Start directly with the problem or result

**Weak**

> With the rapid development of artificial intelligence, log volumes keep growing, and efficient log sampling has become an important concern for enterprises. This article introduces our practice in four parts: background, approach, experiments, and summary.

**Usable**

> Across 30 days of agent run records—about 360k total, or roughly 12k per day—reviewing a random 10% sample still missed about 90% of severe issues, because severe failures account for only 2.1% of records and random sampling rarely picks them. We changed the approach: first stratify by failure signals, then keep a small random sample of normal traffic. Replaying the same 30 days of records across 3 business lines, the severe-issue miss rate fell to 12%, while review volume (record count) rose by about 18%.
>
> This is not a story about "a higher sampling rate." The drop in missed issues comes from concentrating the review budget on trajectories likely to fail; the cost is that costly trajectories make up a larger share of the sample, raising peak demand on the human review queue. The sections below give the stratification rules, the replay method, and where the approach breaks down.

What changed: Industry boilerplate is gone; "background, approach, experiments, and summary" is a table of contents, not information. The opening gives concrete scale, the problem, and the result; the second paragraph states the mechanism and the cost and previews the boundary.

## 3. Key takeaways: Judgments, not a table of contents

**Weak**

> This article first introduces the problems with existing sampling methods, then presents the stratified sampling design, and finally validates its effectiveness with replay experiments.

**Usable**

- In replay over 30 days and 3 business lines, stratification by failure signals cut the severe-issue miss rate from 90% to 12%, while total review volume rose by only about 18%.
- The gain comes mainly from three types of signal: negative user feedback, unusually long or costly trajectories, and a 48-hour window after a model or prompt change. The old rule that looked only at token count missed 21% of severe issues.
- Replay is not a production experiment: we have not shown that the real production miss rate falls by the same amount. The P95 review wait time for costly trajectories rose by 26%, so they need a separate queue cap.

What changed: Each bullet is a complete judgment with numbers, mechanism, or limits; reading only these three bullets gives the reader the conclusion and its boundary. Every number in the key takeaways must have a source and conditions in the body.

## 4. Subheadings: Make the argument readable from the headings alone

**Weak**

> Background / Design / Experimental evaluation / Summary and outlook

**Usable**

> Why a random 10% misses severe issues  
> Use three failure signals to allocate review budget  
> Replay results: Miss rate falls, but queue peaks rise  
> When these rules do not apply  
> How to integrate and reproduce

What changed: Subheadings answer "what does this section prove or explain"; together they form the line of argument. A question-style heading must be answered directly in the section's first paragraph.

## 5. Paragraphs: One judgment per paragraph, conclusion first

**Weak**

> This approach works very well. We ran many experiments. First, we compiled historical failure samples; second, we designed stratification rules; finally, we ran replay validation. The results show that the approach is excellent and worth adopting.

**Usable**

> **Concentrating the review budget on trajectories likely to fail is more effective than raising the random sampling rate.** Across about 360k records accumulated over 30 days, a random 10% covered only about 10% of severe issues; severe failures account for only 2.1% of records, so random sampling almost always draws normal trajectories. The stratification rules first sort trajectories by three failure signals, then keep a 5% random sample of normal traffic. In replay, with review volume up 18%, the severe-issue miss rate fell from 90% to 12%.

What changed: The first sentence is the paragraph's judgment; the rest explains the mechanism with data, then supports it with the method and one result. Removing "first/second/finally" lets cause and contrast connect the sentences. Not every paragraph needs bold text; it is used here only to show the topic sentence.

## 6. Sentences with numbers: Give conditions, baseline, absolute and relative values together

**Weak**

> Performance improves 3×, GPU memory drops 6×, the results are significant, and we lead across the board.

**Usable**

> At 32 concurrent requests and 8K context, under the same inference-stack configuration, the median P95 time-to-first-token across 5 runs fell from 2.90 s to 1.71 s, or 59% of baseline (a 41% relative reduction); peak GPU memory fell from 48 GB to 8 GB, or 1/6 of baseline. Beyond 16K context, the latency gain narrows to under 8%. This result has not been validated at 64 concurrent requests.

What changed: It states the baseline, version, conditions, number of runs, and absolute and relative values; replaces the ambiguous "6× lower" with "1/6 of baseline"; replaces "the highest" with a typical range and states what was not tested. If this is a headline number, the abstract and figure captions must keep the same measurement basis.

## 7. Limitations: Write a choice guide, not a disclaimer

**Weak**

> Due to time constraints, this approach still has some shortcomings. We will continue to improve it in the future, and we welcome your criticism and suggestions.

**Usable**

> These rules suit teams that need human review but whose budget cannot cover all traffic. They are not suitable in two cases:  
> 1. **Low traffic or an extremely low failure rate**: Reviewing all traffic, or a high share of it, is affordable, and the complexity of stratification brings no benefit.  
> 2. **Estimating the overall failure rate**: The share of a stratified sample does not equal its share of traffic, so computing pass rates directly from it would be distorted; we use a separate random 5% subsample for an unbiased estimate.  
> Not yet validated: whether the thresholds still hold when business lines are pooled (the replay covers only 3 business lines); the real production miss rate (this report draws only on historical replay); and the long-term effect of longer wait times for costly trajectories. If, after launch, the severe-issue miss rate exceeds 20%, or the review-queue P95 wait time exceeds 24 hours, the team should revert to random sampling.

What changed: "Shortcomings" becomes who the rules suit and do not suit, how to avoid misuse, what remains unvalidated, and the conditions for reverting. Limitations are part of the result, not a moral posture.

## 8. Figure captions: Self-contained conditions, reading guide, and conclusion

**Weak**

> Figure 2: Comparison of different sampling methods.

**Usable**

> Figure 2 | Severe-issue miss rate (lower is better) for random 10% sampling and stratified sampling (review volume about +18%) in the same historical replay over 30 days and 3 business lines. Bar height is the equal-weight mean of values computed separately for the 3 business lines; error bars show the min–max range; each business line uses the same human annotations as ground truth, N=3 business lines. Stratified sampling cuts the miss rate from 90% to 12%, but results vary widely across business lines (7%–19%); business lines with small samples need to be read separately. Data and scripts: `eval/replay-30d`.

What changed: It states the conditions, metric direction, aggregation, error bars, reference ground truth, and data source; when the body explains the figure, it only needs to emphasize which line or bar deserves attention, without repeating every condition.

## 9. Tone: Replace "empowering" and "closing the loop" with concrete actions

**Weak**

> In today's AI era, this optimization is not only a technical breakthrough but also a reflection of engineering thinking. Notably, it perfectly balances performance and cost, empowers the business, and closes the loop.

**Usable**

> This change does one thing: it merges the repeated configuration reads for each trajectory into one read and caches the result by configuration version. It cuts configuration reads by 37% and introduces a new failure mode: after a configuration update, the old cached version can persist for up to 60 seconds. For configuration that must take effect within seconds, we bypass this cache.

What changed: Evaluations with no object ("breakthrough," "perfect," "empower," "close the loop") are gone; the action, number, and side effect are stated. Judgment is allowed; it must rest on checkable facts.

## 10. When cutting, preserve the claim first

**Original**

> To reduce time-to-first-token without affecting production stability, we ran 5 load tests in staging at 32 concurrent requests and 8K context. P95 fell from 2.90 s to 1.71 s (a 41% relative reduction); beyond 16K context, however, the gain narrowed to within 8%.

**Over-trimmed (wrong)**

> We ran load tests, and P95 fell by 41%, which is a significant improvement.

What was lost: the staging environment, 32 concurrent requests, 8K context, 5 runs, the absolute values 2.90→1.71 s, the narrower gain beyond 16K, and the goal of "not affecting production stability" (whether that goal counts as necessary motivation depends on context).

**Trim that preserves the claim (right)**

> At 32 concurrent requests and 8K context in staging, P95 across 5 load tests fell from 2.90 s to 1.71 s (a 41% relative reduction); beyond 16K, the gain narrowed to within 8%.

If space allows, keep the purpose, "to assess launch risk"; uninformative evaluations such as "a significant improvement" can be cut. The test is not word count but whether every condition, scope, and consequence that changes how the reader understands the result is still present.

## 11. A complete fictional example

> **Title**: Replace random log sampling with failure-signal stratification: severe-issue miss rate falls from 90% to 12% in replay
>
> **Lede**: Across 30 days of agent run records—about 360k total, or roughly 12k per day—a random 10% sample sent to human review still missed about 90% of severe issues. These failures account for only 2.1% of records, so random sampling rarely picks them. We changed how the review budget is allocated rather than simply raising the sampling rate.
>
> **TL;DR**
> - In historical replay over 30 days and 3 business lines, stratified sampling cut the severe-issue miss rate from 90% to 12%, while total review volume (record count) rose by about 18%.
> - Three signal types were most effective: negative user feedback (100% enter the queue), unusually long or costly trajectories (above the P99 threshold), and a 48-hour window after a model or prompt change.
> - This is historical replay, not a production experiment; the P95 review wait time for costly trajectories rose by 26%, so a queue cap is needed at launch.
>
> **What went wrong**: Severe failures are rare but costly. Random sampling is inefficient for rare, important events; simply raising the sampling rate from 10% to 30% makes review volume 3× as large and may still miss long-tail failures.
>
> **What we did**: First compute three failure signals for each trajectory: negative feedback or a change-window match sends every matching trajectory into the queue; costly trajectories get priority within budget; the remaining normal traffic keeps a 5% random sample for unbiased estimates. Each trajectory enters the queue only once, avoiding duplicate use of budget.
>
> **Replay results**: Against the same human annotations, random 10% missed 90% of severe issues and the stratified scheme missed 12%; by business line the range was 7%–19%, with the line with the smallest sample showing the most variation. Review volume rose from about 10% of records to 11.8%. Arithmetic check: if severe failures are 2.1% of records and a random 10% sample is independent of failure, expected coverage is about 10% (about 90% missed); the stratified 90%→12% is an observed replay result, not derived directly from the sampling rates. We did not observe the miss rate improving or worsening monotonically over time, but 30 days is too short to cover a major model release.
>
> **Boundaries**: A stratified sample cannot be used directly to estimate the overall pass rate; a separate random 5% subsample is needed. Teams with very low traffic or an extremely low failure rate are not suited to taking on this added complexity. Production effects and wait times for costly trajectories remain unvalidated.
>
> **How to integrate**: Rules are configured in `sampling/policy.yaml`, and the replay script is `eval/replay-30d` (fictional paths); the 100% queue is disabled by default. Run a 2-week canary on a single business line first, and expand only after reaching a miss rate below 20% and a P95 wait time below 24 hours.

Note: This example does not introduce a "latest SOTA" or "unanimous user praise" that was not supplied; every number traces back to the scope of "the same annotations, 30 days, 3 business lines," and the conclusion retains counterexamples and revert conditions. In real writing, also include the full measurement-basis table, data sources, and figure captions.


## 12. Engineering exploration: From feature list to decision record

The following is a fictional editing example. All measurements, settings, and implementation details are illustrative; they are not a claim about any real project.

**Weak**

> We comprehensively optimized the execution path through innovative batching and memory reuse. The results demonstrate a significant performance improvement while maintaining correctness, laying a solid foundation for future work.

**Usable**

> At batch size 32, the baseline took 18.0 ms per request (median of five warm runs). Profiling showed repeated preparation of the same input. Sharing the prepared buffer reduced the median request time to 13.5 ms. A second prototype also removed one copy, but two of 100 fixed-input predictions changed; it was not retained because the current path requires exact agreement.
>
> The final implementation shares preparation only when the input layout and format match. Other cases use the original path. The fixed-input checks for the retained path matched the baseline, but cold requests and higher concurrency were not measured.

What changed: the opening identifies an actual cost; the trial results explain the retained implementation and discarded experiment; correctness requirements and untested conditions constrain the conclusion. The revision is a record of engineering judgment rather than a list of claimed improvements. In a real report, use the original measurements and exact validation conditions; never substitute numbers from this example.
