# Reading a paper for method

To learn what a defended claim looks like, take a published paper apart in the order this manual teaches: first the objective, then the graph, then the claims and their evidence. This chapter does that for two graph-learning papers and leaves a third as an exercise.

The grades are per row, not per paper. An impressive idea and a well-defended claim are different things, and most papers have both full and empty rows.

## The reading routine

1. **State the objective.** What does the paper want more of? What may it not exceed? Where does that constraint come from, and is it measured?
2. **Name the kind of edge**, if there is a graph, and the reason it should matter (see the [Why a graph?](03-why-a-graph.md) chapter).
3. **Copy the claims** from the abstract and the contribution list. Reword each as one sentence with its scope.
4. **Find the evidence** for each claim: the table or figure that carries it, and the controls beside it.
5. **Grade each row:** full (evidence and controls), thin (evidence, weak controls), or empty (asserted).
6. **List every component** the method introduces. Does each have a row?
7. **Write the day-one ledger:** the objective and the table the authors would have needed before running anything. A finished paper hides the order of decisions, so this step is where you practise planning.

Read the appendix before calling anything missing.

## Example 1: MaNGO

Dahlinger et al., "MaNGO - Adaptable Graph Network Simulators via Meta-Learning", NeurIPS 2025 ([arXiv:2510.05874](https://arxiv.org/abs/2510.05874)). A learned simulator predicts how a body deforms, and adapts to an unknown material from a few example simulations. Read it for a constraint that defines the whole paper, and for how its controls are built.

### The objective

| Part | In this paper | Is it shown? |
| --- | --- | --- |
| Want more of | Accurate prediction of deformation over time, for materials not seen in training | Yes: prediction error on four tasks |
| May not exceed | No retraining for a new material; the material parameters are unknown at test time; only one to four example simulations are available | Yes: every experiment runs under this setting |
| Where the constraint comes from | Retraining and collecting data for each new material are said to be costly or impossible | Argued with citations, not measured. No baseline that briefly retrains a standard simulator on the example simulations was found |
| Cost of the method | Speed and memory | Measured on one task: about 19 ms for a whole prediction, against about 500 ms for the step-by-step baseline. Memory grows in proportion to the number of predicted steps |
| Loss, metric, objective | The model is trained and scored on prediction error. The stated purpose is use in fields such as robotics | Loss and metric match. The step from low error to usefulness in a real task is not tested |

The constraint is what makes this a paper. If the material parameters were known, the model that is given them (the oracle) would simply be better. Because they are unknown, the oracle becomes a ceiling to report, and a model with no examples becomes the lower reference point. The contribution is how much of the distance between the two the method covers.

### The graph

- **Kind of edge:** part of the object. Edges join neighbouring points of the mesh that represents the body.
- **Why it should matter:** forces pass between neighbouring points, so the state of one point tells you about the next.
- **Controls:** none. Every method compared uses the same mesh, so the graph itself is never tested. The paper's claims are about adaptation, not about the graph, which makes this a reasonable limit of scope.

### The ledger

| Claim or question | Evidence | Controls | Grade |
| --- | --- | --- | --- |
| Meta-learning lets the simulator adapt to unseen material parameters from 1 to 4 example simulations, close to an oracle | Figure 4: four tasks, five seeds, 95% confidence intervals | Lower reference: the same decoders with no examples. Ceiling: an oracle given the true parameters. Simpler alternative: a two-stage model that predicts the parameters explicitly | Full |
| The new decoder beats the two existing decoder designs | Figure 5 left, run in the oracle setting so that only the decoder differs | All models have about three million parameters and the same 48-hour training budget; the noise level of the step-by-step baseline is tuned per task | Full, though the gap is large on one task and small on the others |
| One baseline fails on the bending task for a structural reason | Appendix B gives a mathematical argument | The failure is also visible in Figure 4 | Full |
| The learned summary of the examples encodes the material property | Figure 5 right: a two-dimensional summary, coloured by the property | One task only; shown as a picture, not a number | Thin |
| The extra training loss that predicts the parameters helps (Section 3.2) | None found in the paper or appendix | No version without it is reported | Empty |
| Measurement: are the tasks a fair test? | Four tasks from three simulators | Two tasks are new and the other two are the authors' extension of an earlier one; no outside benchmark | Thin |
| Attribution: could the test set have leaked? | Appendix F: hyperparameters and checkpoints chosen on a separate validation split | Stated explicitly | Full |
| Boundary: where does it fail or cost more? | Limitations section; Figure 6 on noisy and missing observations | Memory cost stated; fixed mesh only; robustness shown on one task | Full |

What to copy from this paper:

- **State the constraint in the first paragraph.** The reader knows from the abstract what the method may not use.
- **Turn the unconstrained method into a ceiling.** A lower reference point and a ceiling turn a number into a statement: "we close most of the gap to the oracle".
- **Isolate one component.** Comparing decoders in the oracle setting removes the adaptation part from the comparison.
- **Hold every method to the same budget.** Equal parameter counts and equal training time answer the fairness question before it is asked.
- **Report what the method costs.** The memory price of the speed gain is in the paper.

What an examiner would still ask: "How does it compare with briefly retraining a standard simulator on those four examples?" "What happens without the extra training loss?" "Does it work on a benchmark you did not build?"

## Example 2: CF-GNNExplainer

Lucic et al., "CF-GNNExplainer: Counterfactual Explanations for Graph Neural Networks", AISTATS 2022 ([Proceedings of Machine Learning Research 151:4499-4511](https://proceedings.mlr.press/v151/lucic22a.html)). The method explains a node's prediction by finding the fewest edge deletions that change it. Such an explanation is called counterfactual: it says what would have to be different. The paper is nine pages with a simple method, so you can rebuild its ledger in an hour. Read it for an objective whose two parts pull against each other.

### The objective

| Part | In this paper | Is it shown? |
| --- | --- | --- |
| Want more of | Predictions that change: an explanation found for as many nodes as possible | Yes: the share of nodes with no explanation, per dataset |
| May not exceed | As few deleted edges as possible; deletions only | Yes: the number and the proportion of edges removed, reported as separate columns |
| Where the constraint comes from | The definition of a counterfactual explanation in the explainability literature: the smallest change that alters the outcome | Cited |
| The trade-off | The training loss adds a term for changing the prediction and a term for staying close to the original graph, with a weight between them | The weight was searched over two values. No figure shows how the results move as the weight changes |
| Loss, metric, objective | Loss: change the prediction with a small edit. Metrics: four numbers, including how many removed edges lie in a planted pattern. Objective: explanations that help a person debug a model or design a molecule | Loss and metrics are stated clearly. No test involves people or a real domain. Agreement with planted patterns stands in for usefulness, and the paper says why |

The two parts are reported as separate numbers. One combined score would have hidden the trade between them. On the densest dataset the cost of the constraint is visible: 39% of nodes get no explanation at all.

### The graph

- **Kind of edge:** part of the object, by construction. The three datasets are synthetic graphs with small patterns planted in them.
- **What the claims are about:** the trained model, not a domain. An explanation here says which edges the model relied on.
- **Boundary:** the motivating example is drug design, where deleting a bond can produce a molecule that cannot exist. The experiments do not go there.

### The ledger

| Claim or question | Evidence | Controls | Grade |
| --- | --- | --- | --- |
| Using only edge deletions, the method finds an explanation for most nodes on three datasets, removing fewer than 3 edges on average, with at least 94% accuracy | Table 2. Share of nodes with no explanation: 0.21, 0.07, 0.39. Mean edges removed: 2.09, 1.47, 2.39. Accuracy: 0.94, 0.96, 0.96 | The abstract's numbers match the table, and the scope (edge deletion, node classification) is stated | Full |
| It is better than alternatives | Tables 2 and 3: a random baseline as sanity check, two neighbourhood heuristics, and an adapted subgraph explainer | The authors say no prior method solves this task and that the adapted explainer was not designed for it. They report the one case where a heuristic wins (0.99 against 0.96 accuracy) | Thin, and honestly described |
| The explanations are minimal | Smaller than the baselines' | No comparison with the true minimum, which exhaustive search could give on the two small datasets | Thin |
| Measurement: do the datasets test the claim? | Three synthetic datasets with known planted patterns | The reason is given: no real node-classification dataset has ground-truth explanations. Accuracy is computed only on nodes inside the patterns | Thin, with the reason stated |
| Attribution: is the difference real? | Supplement: standard deviations across nodes and t-tests, with two non-significant comparisons reported | One trained model per dataset and no repeated runs. Settings were chosen as those producing the most explanations, and no validation set is mentioned | Thin |
| Design: does the closeness term in the loss matter? | The trade-off weight was searched over two values | No table shows the method without the term or across weights | Empty |
| Boundary | Conclusion: edge deletions only, node classification only; computing cost given | The 39% of nodes with no explanation on the densest dataset | Full |

What to copy from this paper:

- **Report both parts of the objective as separate numbers.**
- **One claim, with numbers, that the table repeats exactly.**
- **A random baseline.** It shows the task is not trivially easy.
- **Say what your metric stands in for.** The paper explains why planted patterns replace a test with real users.
- **Report your own losses.** The baseline's win and the non-significant comparisons are in the paper, which makes the other results more credible.

What an examiner would still ask: "How do the results move as the weight between the two terms changes?" "How far are your explanations from the true minimum?" "Would a person find these explanations useful?"

## Exercise: GALE

Wang et al., "Equivalence is All: A Unified View for Self-supervised Graph Learning", ICML 2025 ([Proceedings of Machine Learning Research 267:65776-65789](https://proceedings.mlr.press/v267/wang25ez.html)). The method, called GALE, learns node representations without labels. It asks that nodes which are equivalent get similar representations, where equivalent means either interchangeable in the graph's structure or alike in their attributes. Take it apart yourself with the routine above. These questions point the way.

The objective:

1. The model is trained without labels and then scored on classification tasks. State the loss, the metric and the objective, and say what links each to the next.
2. What may the method not exceed? Look for "linear time" in the abstract and for entries marked out of memory in the tables. Is the method's own cost reported?
3. Where do those constraints come from? Who needs representations learned without labels, and under what budget?

The graph:

4. The node datasets are citation and co-purchase networks. Which kind of edge is that? If one citation were missing from the data, what could happen to a node's structural equivalence class?
5. Attribute equivalence groups nodes with similar features. Which kind of claim is that, and which comparison does the [Why a graph?](03-why-a-graph.md) chapter ask for in that case?

The ledger:

6. The abstract lists six contributions. Which are claims an experiment can test, and which are ways of viewing existing methods?
7. Table 1 reports how many nodes have a structurally equivalent partner in each dataset. Compare it with the gains in Table 6. What pattern would you expect if structural equivalence drove the gains, and do you see it?
8. Which experiment separates the structural part from the attribute part? Check the appendix too.
9. Set the margins in Tables 5 and 6 against the standard deviations printed beside them. Which wins are clear?
10. Were the baselines re-run under one protocol or taken from earlier papers? Where does the paper say?
11. Table 4 ablates someone else's method to support a conceptual claim. What exactly does it show, and what does it leave open?
12. Does the title's claim match the scope of the evidence?
13. Write the day-one ledger for this paper, with the objective above it.

Compare your answers with a labmate's, or give them to the AI examiner in "mode: target".

## How this chapter was made

Examples 1 and 2 were graded from the full papers, appendices included, on 26 November 2026. The objective and graph sections were added on 1 December 2026 after re-reading the relevant passages. The links were checked on 3 December 2026. The grades are one reader's judgement against this manual's why questions, not a verdict on the papers' value. If you disagree with a grade, say which table changes it; that disagreement is the skill being trained.

---

Previous: [Lookup manual](06-lookup-manual.md) · [Contents](../README.md#the-chapters) · Next: [Commenter probes](08-commenter-probes.md)
