# The why questions

A defense is a set of "why" questions about your claims, and each one asks for evidence you must have planned. This chapter gives the eight questions and the table, called the ledger, that keeps a claim and its evidence side by side.

## The one idea

Every examiner question asks for the evidence behind a specific claim. If the experiment that produces that evidence was never planned, no good answer exists on the day.

So write your claims and their evidence in a table before you run experiments. This manual calls that table the ledger. A paper usually has one to three claims, and your defense is the ledger read aloud.

When a row is empty you have two honest moves: run the missing experiment, or narrow the claim until your evidence covers it. Narrowing is legitimate. A small claim that is fully supported beats a large claim with holes.

## The eight questions

Almost every question you will be asked is one of these eight. An ablation, used in question 3, means removing or replacing one part of your method to measure what that part contributes. A baseline, used in question 4, is an existing or simpler method that you run for comparison. The [Glossary](10-glossary.md) chapter explains the other working words, such as seed, split and control.

| # | Family | The question | A good answer contains |
| --- | --- | --- | --- |
| 1 | Problem | Why this problem, and what would count as solving it? | Who is worse off if it stays unsolved, and the success criterion, stated before any method is named |
| 2 | Gap | Why do existing methods fall short? | A failure of a named method, measured on that criterion, not an assertion |
| 3 | Design | Why each component? | An ablation: the result with that component removed |
| 4 | Comparison | Why these baselines? | Strong simple baselines, tuned with the same effort as your method |
| 5 | Measurement | Why this dataset, split and metric? | The metric is the criterion from question 1, or a stated stand-in for it; splits fixed before tuning |
| 6 | Attribution | Why believe the gain is real? | Spread over seeds and splits; no test-set information in any choice |
| 7 | Mechanism | Why does it work? | Evidence for the explanation, or the explicit label "hypothesis" |
| 8 | Boundary | Where does it fail? | A setting where it should not work, and what you observed there |

Applied work adds one more question that is not numbered, because it appears inside several of the eight: why does your method use this structure at all? For this lab that is "Why a graph?", and it has its own chapter, [Why a graph?](03-why-a-graph.md).

One further question sits above all eight, because it applies to every answer you give: which parts did you verify yourself, and can you explain them without help? It matters most when AI tools did part of the work. The [Working with AI](04-working-with-ai.md) chapter covers it.

## The objective comes first

The success criterion in question 1 is your objective. Questions 2, 4, 5 and 8 are all measured against it. A method "falls short" only relative to what counts as success. So state the objective before anything else. It has two parts.

| Part | What it is | Examples |
| --- | --- | --- |
| What you want more of | The quality you are trying to improve | Accuracy, forecast error, ranking quality |
| What you may not exceed | A budget or rule the solution must respect | Time per prediction, memory, training cost, number of labels, data you are allowed to see |

The second part is often what gives a method its reason to exist. Take an invented example: a small model trained to imitate a large one. On accuracy alone it usually loses to the large model. Its claim makes sense only in the form "with at most B milliseconds per prediction, we reach accuracy a". If the budget is never stated, the examiner compares it with the large model, and the contribution disappears.

Four things follow.

- **Hold the baselines to the same budget.** The method that ignores the budget becomes a ceiling to report, not a competitor.
- **Report the trade-off.** Show quality against cost at several budgets. One number hides what was given up.
- **Say where the constraint comes from.** Who imposes the budget, and what is the evidence that they do? A constraint picked after the results, to rescue a method that lost, protects nothing.
- **Keep three things apart:** the loss (what the model optimizes), the metric (what you report) and the objective (what someone wants). Say how each stands in for the next.

Write the objective above your ledger before you fill in the first row. The [Reading a paper](07-reading-a-paper.md) chapter shows two published papers taken apart this way.

## The ledger

Keep one row per claim, fill it before running experiments, and update it for each seminar. A control is a comparison run that rules out another explanation for the result; baselines and ablations are controls. The first row is an invented example using a graph convolutional network (GCN).

| Claim (one sentence, with scope) | Evidence | Result that would refute it | Component it rests on | Controls | Status |
| --- | --- | --- | --- | --- | --- |
| On node classification over datasets A to C, adding edge reweighting to a GCN improves accuracy | Table 2, mean over 10 random splits | The gain lies inside the seed spread, or a tuned plain GCN matches it | Edge-reweighting module | Plain GCN with the same tuning budget; our model with the module removed | Ablation done; baseline tuning pending |
|  |  |  |  |  |  |

Two rules keep the ledger honest:

- A claim with nothing in the "would refute" column is not yet a claim.
- Every component you present as a contribution must appear in the "rests on" column of some row. A component that supports no claim should leave the paper.

## Before each seminar

Five minutes with the ledger open:

- [ ] Say each claim in one sentence without using your method's name.
- [ ] Point to the slide and the number that support it.
- [ ] Mark which ledger rows changed since the last report.
- [ ] Name your weakest row and what you will do about it.
- [ ] Prepare one sentence for the question you hope nobody asks.

### When you do not have the answer

Say what you did not test, then state the narrower claim you can defend: "We did not test that. What our results support is ...". Never invent a result or an explanation on the spot. Afterwards, add the missing row to the ledger.

## References

The published sources behind the eight questions are listed at the end of the [Lookup manual](06-lookup-manual.md#references), next to the entries that cite them.

Stating objectives before comparing alternatives is an old idea from decision analysis. Two books develop it: Keeney, *Value-Focused Thinking: A Path to Creative Decisionmaking* (Harvard University Press, 1992), and Hammond, Keeney and Raiffa, *Smart Choices: A Practical Guide to Making Better Decisions* (1999). Neither is about machine learning, and neither is free online. The four consequences listed under "The objective comes first" are this manual's own application of the idea.

---

Previous: [Why design first](01-why-design-first.md) · [Contents](../README.md#the-chapters) · Next: [Why a graph?](03-why-a-graph.md)
