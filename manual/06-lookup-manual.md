# Lookup manual

Open this chapter at the question you were asked or expect. Each entry gives the question as examiners phrase it, the two follow-ups that usually come next, a weak and a strong answer, and what to run. Examiners follow the weakest answer downward, so practise every question to its second follow-up.

Abbreviations: GNN, graph neural network; GCN, graph convolutional network; MLP, multilayer perceptron; GAT, graph attention network; GraphSAGE, a GNN that samples and aggregates neighbours. Papers named here are listed under References at the end of this chapter.

## 1. Problem: why this problem, and what would count as solving it?

- **Asked as:** "What are you trying to do?" "Who cares?"
- **Follow-ups:** "Say it without jargon." Then: "What changes if you succeed?"
- **Weak:** "Y has received little attention." Unstudied is not the same as important.
- **Strong:** names who uses the output, what goes wrong for them today, and by how much.
- **Do:** write two sentences in the style of the Heilmeier Catechism: your objective with no jargon, and the difference success would make.

### On the objective

- **Asked as:** "What would count as solving it?" "Why does that budget matter?" "Is your metric what the user cares about?"
- **Weak:** "We aim to improve performance." On what, for whom, and within what limits?
- **Strong:** "We want the lowest forecast error with at most B milliseconds per prediction. That budget comes from \[who needs it\], as shown by \[evidence\]. The unconstrained model reaches e and serves as our ceiling."
- **Do:**
  1. Write what you want more of and what you may not exceed.
  2. Name who imposes each limit.
  3. Say how your loss, your metric and the real goal relate.
  4. Hold every baseline to the same limits.
- **Trap:** discovering the constraint after the results. "Ours is lighter" is a defense only if the budget was stated first and someone needs it.

## 2. Gap: why do existing methods fall short?

- **Asked as:** "Why can't existing method M do this?"
- **Follow-ups:** "Did you run M yourself or copy its reported numbers?" Then: "How much did you tune it?"
- **Weak:** "Existing methods ignore heterophily / dynamics / higher-order structure."
- **Strong:** "M drops from a to b as property P increases. Figure 1 shows this on our data."
- **Do:** run one motivating experiment that shows the failure before you propose the fix.
- **Graph note:** claimed weaknesses of standard GNNs have repeatedly shrunk under careful evaluation. Platonov et al. found standard GNNs almost always beat heterophily-specific models on better benchmarks. Luo et al. found tuned classic GNNs matched or exceeded graph transformers on 17 of 18 datasets. "GNNs cannot handle P" therefore needs your own evidence.

## 3. Design: why each component?

- **Asked as:** "What happens if you remove this module?" "Is it necessary?"
- **Follow-ups:** "Did you re-tune after removing it?" Then: "Could something simpler do the same job?"
- **Weak:** "The full model gets the best score." That does not say which part earns it.
- **Strong:** a table with one row per component removed, each re-tuned, plus rows where the component is replaced by its simplest alternative.
- **Do:**
  1. Leave-one-out: remove each component in turn.
  2. Replace-with-simple: for example, learned attention replaced by mean aggregation.
  3. Parameter-matched control: if a component adds parameters, compare against a baseline of equal size.
  4. Interaction: if you claim two components are complementary, show all four combinations.
- **Name three kinds of setting.** The setting you are studying, such as "module on or off". The settings you must re-tune for every case you compare, such as the learning rate. The settings you hold fixed. An ablation is fair only if the second kind was re-tuned for the reduced model. The fixed ones limit how far your conclusion reaches, so list them. (The Deep Learning Tuning Playbook calls these scientific, nuisance and fixed hyperparameters; see the [Bibliography](11-bibliography.md) chapter.)
- **Complexity test.** A component earns its place only if its gain is larger than the noise between runs and is worth what it adds in parameters, code and training time. A small gain needs a very simple component.
- **Trap:** running the ablated model with hyperparameters tuned for the full model biases the table toward the full model.
- **Why examiners insist:** Lipton and Steinhardt list failure to identify the source of empirical gains as a main flaw of ML papers, for instance when the gain really came from hyperparameter tuning.

## 4. Comparison: why these baselines?

- **Asked as:** "Is the comparison fair?"
- **Follow-ups:** "How many configurations did you try for the baseline, and for yours?" Then: "Does a model without the graph do as well?"
- **Weak:** "We use the numbers reported in the original papers." Their splits, preprocessing and tuning differ from yours.
- **Strong:** "All methods run in our pipeline on the same splits with the same tuning budget of N configurations. The search spaces are in the appendix."
- **Do:** include three kinds of baseline.
  1. A tuned classic model (GCN, GAT, GraphSAGE).
  2. A graph-free model, such as an MLP on node features, to show the graph is used.
  3. The trivial baseline for your task: last value for forecasting, popularity for recommendation, simple averaging for ensembles.
- **Rule for related work.** Every method in your related-work section that can be applied to your problem appears as a baseline. For each one that cannot, say which of your requirements it fails. (From Foerster's guide; see the [Bibliography](11-bibliography.md) chapter.)
- **Evidence this matters:** Errica et al. re-evaluated five GNNs over nine benchmarks in more than 47,000 experiments and compared them with structure-agnostic baselines. Shchur et al. showed that differing training procedures prevent fair comparison of architectures.

### When no existing method fits your setting

Sometimes your requirements rule out every published method. That can be a real result of the problem. The examiner will test two things: whether it is true, and whether you drew the requirements so that it would be true.

**Show that it is true.** "To our knowledge, no existing method handles this setting" is acceptable only with evidence behind it. Give a table with the nearest methods as rows and your requirements as columns, marking which requirement each method fails. Say how you searched: where, with which terms, and when.

**Then build the comparison from what exists.**

| Comparison | How to build it | What it shows |
| --- | --- | --- |
| Trivial baseline | A trivial rule: last value, most common class, random choice | That the task is not trivially easy |
| One requirement relaxed | Run an existing method that breaks exactly one requirement, and label it so | What that requirement costs. It is a ceiling to report, not a rival you beat |
| Nearest method, adapted | Change a close method as little as possible so it runs in your setting; tune it as carefully as yours; say it was not designed for this | Whether something new was needed at all |
| The obvious assembly | Chain existing parts the way a practitioner would | Whether your method beats the simple solution anyone could build |

An invented example. You forecast load in a sensor network under three requirements: new sensors appear every day, the model cannot be retrained, and a prediction must take under 5 milliseconds. Suppose no published method meets all three. Your table shows that method A needs retraining for new sensors, B is too slow, and C handles only a fixed set of sensors. You then report A retrained daily (the price of "no retraining"), B without the time limit (the price of speed), C on the sensors that never change, the last-value rule as the trivial baseline, and "copy the forecast of the nearest known sensor" as the obvious assembly.

Two warnings.

- **Do not build an opponent in order to beat it.** A baseline that is untuned, or that nobody would use, proves nothing. The test: would a practitioner facing this problem really try it?
- **Having no competitor is a warning sign as well as a selling point.** Go back to question 1 and ask who needs all of these requirements at once. If you cannot say, the requirements may have been drawn around your method.

AI tools are good at finding near methods and at proposing which requirement to relax. Log the search and open the papers, as the [Working with AI](04-working-with-ai.md) chapter describes.

## 5. Measurement: why this dataset, split and metric?

- **Asked as:** "Why this dataset?" "Why this metric?"
- **Follow-ups:** "Does a better metric value mean the real goal improved?" Then: "Would the ranking change with another split?"
- **Weak:** "These are the standard benchmarks."
- **Strong:** says which property of each dataset makes it a test of the claim, and reports that property (size, homophily, sparsity, time span).
- **Do:**
  - Use several random splits, not one fixed split.
  - Match the metric to the task. On imbalanced tasks such as anomaly detection, accuracy says little; report area under the precision-recall curve.
  - State which goal you claim. In finance, prediction accuracy and trading return are different claims.
- **Evidence this matters:** Shchur et al. used 100 random splits per dataset and found model rankings changed dramatically between splits.

## 6. Attribution: why believe the gain is real?

- **Asked as:** "Is the difference significant?" "How many runs?"
- **Follow-ups:** "What is the standard deviation?" Then: "Did anything touch the test set before the final run?"
- **Weak:** "Ours is 0.4 points higher."
- **Strong:** "Mean and standard deviation over 10 seeds and 10 splits. The gap is three times the spread. Hyperparameters were chosen on validation data only."
- **Do:**
  - Vary seeds and splits, and print the spread in every table.
  - Run the leakage checks in the [Floor](05-floor.md) chapter.
  - Count how many times you evaluated on the test set, and report it.
- **If runs are scarce:** use 3 seeds on the main comparison only, and mark every other number as single-run.
- **Evidence this matters:** Bouthillier et al. showed that data sampling, initialization and hyperparameter choice each move benchmark results markedly. Kapoor and Narayanan documented leakage in 294 papers across 17 fields.

## 7. Mechanism: why does it work?

- **Asked as:** "What is the model actually learning?"
- **Follow-ups:** "Is that shown, or is it your intuition?" Then: "What would you observe if that explanation were wrong?"
- **Weak:** "The attention learns to focus on important neighbours." Attention weights alone do not show that.
- **Strong:** "Hypothesis: the gain comes from down-weighting edges between classes. If so, it should vanish on graphs with few such edges. Figure 5 shows it shrinks from a to b."
- **Do:**
  - Rewrite the explanation as a prediction about a different condition, then test it.
  - Use a synthetic graph where you control the property in question.
  - If untested, write "we hypothesize" in the text.
- **Theory note:** a theorem proved under restrictive assumptions supports your method only where they hold. Say whether your experiments sit inside that regime.
- **Why examiners insist:** Lipton and Steinhardt name the blurring of explanation and speculation as the first of their four troubling trends.

## 8. Boundary: where does it fail?

- **Asked as:** "What are the limitations?"
- **Follow-ups:** "Did you try such a case?" Then: "What result would have made you drop the claim?"
- **Weak:** "Future work includes larger datasets."
- **Strong:** "The method assumes P. On dataset D, where P is absent, it performs no better than the baseline (Table 6). It costs three times the training time."
- **Do:**
  - Run one deliberately unfavourable setting.
  - Give a cost table: training time, memory, number of models trained.
  - Put the scope in the abstract, so the claim and the evidence match.
- **Why examiners insist:** the first item of the NeurIPS paper checklist asks whether the claims in the abstract and introduction match the paper's actual scope.

## Ownership and AI use

Questions such as "Explain this equation" or "How did you use AI?" can follow any of the eight. They are covered in the [Working with AI](04-working-with-ai.md) chapter.

## References

These are the published sources behind the eight questions. Every link was opened again on 3 December 2026. Most sources were checked at the level of the abstract or official page. Lones, Shchur et al. and Platonov et al. were also checked in the body for the statements made in this chapter. The question families, the ledger, the floor and target tiers, the probes and the examiner prompt are this manual's own synthesis.

| Source | Used for | Where |
| --- | --- | --- |
| [Heilmeier Catechism](https://www.darpa.mil/about/heilmeier-catechism), DARPA | Question 1 | Official page |
| [NeurIPS Paper Checklist Guidelines](https://neurips.cc/Conferences/2022/PaperInformation/PaperChecklist) | Question 8; claims matching scope | Conference page, 2022 version |
| Lipton and Steinhardt, [Troubling Trends in Machine Learning Scholarship](https://arxiv.org/abs/1807.03341) | Questions 3, 7 | arXiv:1807.03341; presented at the ICML 2018 debates workshop; also in ACM Queue |
| Lones, [How to avoid machine learning pitfalls: a guide for academic researchers](https://arxiv.org/abs/2108.02497) | General student guidance | arXiv:2108.02497 (version 5, 2024). Journal version: "Avoiding common machine learning pitfalls", Patterns 5(10), 101046, 2024, [doi:10.1016/j.patter.2024.101046](https://doi.org/10.1016/j.patter.2024.101046) |
| Kapoor et al., [REFORMS: Consensus-based Recommendations for Machine-learning-based Science](https://reforms.cs.princeton.edu/) | Reporting checklist, 32 items | Science Advances 10(18), eadk3452, 2024, [doi:10.1126/sciadv.adk3452](https://doi.org/10.1126/sciadv.adk3452) |
| Pineau et al., [Improving Reproducibility in Machine Learning Research](https://jmlr.org/papers/v22/20-303.html) | Origin of the checklist tradition | Journal of Machine Learning Research 22(164):1-20, 2021 |
| Kapoor and Narayanan, [Leakage and the reproducibility crisis in machine-learning-based science](https://reproducible.cs.princeton.edu/) | Question 6, leakage | Patterns 4(9), 100804, 2023, [doi:10.1016/j.patter.2023.100804](https://doi.org/10.1016/j.patter.2023.100804). The linked project page keeps a running list, which had grown to 648 papers in 30 fields by May 2024 |
| Bouthillier et al., [Accounting for Variance in Machine Learning Benchmarks](https://arxiv.org/abs/2103.03098) | Question 6, variance | arXiv:2103.03098; MLSys 2021 |
| Shchur et al., [Pitfalls of Graph Neural Network Evaluation](https://arxiv.org/abs/1811.05868) | Questions 4, 5; splits | arXiv:1811.05868; Relational Representation Learning Workshop, NeurIPS 2018 |
| Errica et al., [A Fair Comparison of Graph Neural Networks for Graph Classification](https://arxiv.org/abs/1912.09893) | Question 4; graph-free baselines | arXiv:1912.09893; ICLR 2020 |
| Platonov et al., [A critical look at the evaluation of GNNs under heterophily: Are we really making progress?](https://arxiv.org/abs/2302.11640) | Question 2; duplicate-node leakage | arXiv:2302.11640; ICLR 2023 |
| Luo, Shi and Wu, [Classic GNNs are Strong Baselines: Reassessing GNNs for Node Classification](https://arxiv.org/abs/2406.08993) | Questions 2, 4; baseline tuning | arXiv:2406.08993; NeurIPS 2024, Datasets and Benchmarks Track |
| Meyes et al., [Ablation Studies in Artificial Neural Networks](https://arxiv.org/abs/1901.08644) | Background on ablation, borrowed from neuroscience | arXiv:1901.08644 |

Venue abbreviations: NeurIPS, Conference on Neural Information Processing Systems; ICLR, International Conference on Learning Representations; MLSys, Conference on Machine Learning and Systems; DARPA, Defense Advanced Research Projects Agency.

---

Previous: [Floor](05-floor.md) · [Contents](../README.md#the-chapters) · Next: [Reading a paper](07-reading-a-paper.md)
