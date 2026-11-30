# GTM Index
## Evaluating AI models for demand generation

I wanted to know whether an AI model could handle the decisions that make a demand-gen workflow useful. Given the same evidence, would it surface the right accounts, recognize weak signals, and do it at a cost that makes sense for repeated use?

I started with account-signal classification. I selected the models, and the benchmark ran the same three event sets through each one. The pilot recorded decision accuracy and cost. The evaluation also checked for high-penalty mistakes, because a confident false positive can send a rep down the wrong path.

## What the pilot showed

Seven models took the same test once. All seven got every event right on the first two sets and five got every signal right on the third. The test was too easy to separate most of the models on accuracy. Cost varied enough to matter, but one run on these cases gives us little reason to expect the same ordering on harder work.

That changed the question for the next round. Before paying for a more expensive model, I'd make the evaluation harder and see if the extra spend buys a measurable improvement. I'd use unseen cases, run more than one trial per model, and report costly errors separately from the average score.

## Example scoring exercise

These fictional examples illustrate the judgment a harder evaluation should test.

| Evidence available | Expected decision | What the model has to get right |
| --- | --- | --- |
| A verified announcement says the target account will open three new locations this quarter. | Flag for review if expansion is relevant to the offer. | Connect the event to the product and cite the source. |
| Three trade publications repeat the same announcement. | Treat the coverage as one event. | Avoid making repeated coverage look like independent evidence. |
| A similarly named company appears in a hiring report. | Hold for verification. | Resolve the account identity before assigning the signal. |
| A year-old announcement resurfaces in a newsletter. | Keep it as context and exclude it from this week's priority queue. | Use the original event date to judge recency. |

This was an initial evaluation of account signals. Campaign planning, campaign management, and downstream pipeline impact are separate questions for future evaluation.
