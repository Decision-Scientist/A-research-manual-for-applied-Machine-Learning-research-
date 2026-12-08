# Floor: the minimum defensible thesis

A thesis passes on a small claim that is fully supported. When time or energy is short, shrink the claim instead of stretching the evidence. This manual uses two levels. The floor is what a thesis cannot do without. The target is what a good conference paper shows. This chapter lists the floor; the Lookup manual describes the target. Agree the narrowed scope with your supervisor early, with the ledger in hand.

## Seven things that must be true

1. **One claim**, in one sentence, with its scope (task, datasets, setting) and the objective it serves.
2. **One fair comparison**: the strongest simple baseline, on the same splits, with the same tuning budget. For a graph method, add one baseline that ignores the graph, such as a multilayer perceptron (MLP) on node features.
3. **One ablation**: your method with the component you call your contribution removed.
4. **Spread reported**: at least 3 seeds for your method and the best baseline in the main table. If you have a single run, say so and do not interpret small differences.
5. **Split hygiene**: test data never informed any choice, including architecture, hyperparameters, early stopping and preprocessing.
6. **A limitations paragraph**: where the method fails, what you did not test, and what result would change your conclusion.
7. **Whiteboard ownership**: you can draw the method, the data flow and the main table from memory, and explain each part. The [Working with AI](04-working-with-ai.md) chapter shows how to get there.

## Floor and target, by question

| # | Question | Floor | Target |
| --- | --- | --- | --- |
| 1 | Problem | One paragraph on who needs this, and one sentence stating the objective | The cost of the gap, quantified; each constraint traced to whoever imposes it |
| 2 | Gap | Cite the failure from prior work | Reproduce the failure yourself on your data |
| 3 | Design | Remove the main component | Remove each component in turn, and replace each with its simplest alternative |
| 4 | Comparison | One strong simple baseline and one graph-free baseline, same tuning budget | All recent competitors re-run under one protocol, tuning budget reported |
| 5 | Measurement | Standard splits and metric, each justified in one sentence | Several random splits, a second metric, dataset properties reported |
| 6 | Attribution | 3 seeds with mean and standard deviation; the leakage checks below | 10 or more runs over seeds and splits, with confidence intervals |
| 7 | Mechanism | Label the explanation "hypothesis" | A diagnostic experiment that could falsify it |
| 8 | Boundary | Name one setting where it should fail | Test it there and report the result |
| All | Ownership | Re-run the main result once from a clean copy of the code | A full reproduction script, code released |

## What to cut first

Cut in this order:

1. Datasets beyond the second.
2. Extra baselines from a family already represented.
3. The mechanism story (keep it as a labelled hypothesis).
4. Sensitivity plots.
5. Secondary tasks.

Never cut equal tuning for the baseline, the main ablation, split hygiene, or the limitations paragraph.

## If the result is negative or marginal

A gain inside the seed spread is not a gain, and you should report it that way. Then restate the claim as what you learned: which component does not help, and under which conditions. Whether that is sufficient for your degree is your supervisor's decision, so ask early.

## Graph-specific leakage checks

- **Transductive setting (training on a graph that already contains the test nodes)**: state that test nodes' features and edges are visible during training and that their labels are not.
- **Temporal data** (traffic, prices, interactions): split by time. No future information may enter features, normalization statistics or graph construction.
- **Duplicates**: check for duplicate or near-duplicate nodes or graphs across train and test. Duplicates in the Squirrel and Chameleon datasets caused exactly this leak (Platonov et al., listed in the Lookup manual's references).
- **Graphs you construct** (nearest neighbours, correlations, knowledge-graph edits): build them from training data only.
- **Model selection**: choose hyperparameters and the stopping epoch on validation data only.

---

Previous: [Working with AI](04-working-with-ai.md) · [Contents](../README.md#the-chapters) · Next: [Lookup manual](06-lookup-manual.md)
