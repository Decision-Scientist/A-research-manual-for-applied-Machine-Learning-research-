# Glossary

These are the working words of this manual, in alphabetical order, with one line each. The last column says where the word is explained in full.

| Word | Meaning in this manual | Explained in |
| --- | --- | --- |
| Ablation | Removing or replacing one part of your method to measure what that part contributes | [The why questions](02-the-why-questions.md); [Lookup manual, entry 3](06-lookup-manual.md#3-design-why-each-component) |
| Baseline | An existing or simpler method that you run for comparison | [Lookup manual, entry 4](06-lookup-manual.md#4-comparison-why-these-baselines) |
| Budget | A limit the solution must respect, such as time per prediction, memory or number of labels. It is part of the objective | [The why questions](02-the-why-questions.md) |
| Ceiling | The result of a method that is allowed to break one of your constraints. Report it to show what the constraint costs. It is not a rival you must beat | [The why questions](02-the-why-questions.md); [Lookup manual, entry 4](06-lookup-manual.md#4-comparison-why-these-baselines) |
| Claim | One sentence saying what is true, with its scope: task, datasets, setting | [The why questions](02-the-why-questions.md) |
| Control | A comparison run that rules out another explanation for your result. Baselines and ablations are controls | [The why questions](02-the-why-questions.md); [Why a graph?](03-why-a-graph.md) |
| Device graph | A graph built as a computing tool, for example from nearest neighbours in feature space. It claims nothing about the domain | [Why a graph?](03-why-a-graph.md) |
| Floor | The least a thesis must show | [Floor](05-floor.md) |
| Homophily, heterophily | In a homophilous graph, linked nodes tend to share a label. In a heterophilous graph they tend to differ | Lookup manual, entries [2](06-lookup-manual.md#2-gap-why-do-existing-methods-fall-short) and [5](06-lookup-manual.md#5-measurement-why-this-dataset-split-and-metric) |
| Hyperparameter | A setting you choose before training, such as the learning rate or the number of layers | [Lookup manual, entry 3](06-lookup-manual.md#3-design-why-each-component) |
| Leakage | Information from the test data reaching training or any design choice. It makes results look better than they are | [Floor](05-floor.md); [Lookup manual, entry 6](06-lookup-manual.md#6-attribution-why-believe-the-gain-is-real) |
| Ledger | The table that keeps each claim beside its evidence, the result that would refute it, and its controls | [The why questions](02-the-why-questions.md) |
| Loss, metric, objective | The loss is what the model optimizes. The metric is what you report. The objective is what someone wants | [The why questions](02-the-why-questions.md) |
| Objective | What you want more of, together with what you may not exceed | [The why questions](02-the-why-questions.md) |
| Oracle | A model that is given information the real method will not have. It serves as a ceiling | [Reading a paper](07-reading-a-paper.md) |
| Seed | The number that fixes the random choices in a run. Results differ between seeds, and that spread is the noise a gain must exceed | [Lookup manual, entry 6](06-lookup-manual.md#6-attribution-why-believe-the-gain-is-real) |
| Shuffled graph | Your graph with its edges rewired at random, while each node keeps its number of neighbours | [Why a graph?](03-why-a-graph.md) |
| Split | The division of the data into training, validation and test parts | Lookup manual, entries [5](06-lookup-manual.md#5-measurement-why-this-dataset-split-and-metric) and [6](06-lookup-manual.md#6-attribution-why-believe-the-gain-is-real) |
| Target | What a good conference paper shows, beyond the floor | [Floor](05-floor.md) |
| Transductive setting | Training on a graph that already contains the test nodes, with their labels hidden | [Floor](05-floor.md) |
| Trivial baseline | The simplest rule for a task, such as the last value or the most common class | [Lookup manual, entry 4](06-lookup-manual.md#4-comparison-why-these-baselines) |
| Tuning budget | How many settings you try when tuning a method. Give every method the same | [Lookup manual, entry 4](06-lookup-manual.md#4-comparison-why-these-baselines) |
| Validation set | Data used to choose hyperparameters and when to stop training, kept apart from the test set | [Floor](05-floor.md) |
| Whiteboard check | Explaining a part aloud from memory, with the screen off | [Working with AI](04-working-with-ai.md) |

If a word you needed is missing, tell whoever maintains this manual.

---

Previous: [AI examiner](09-ai-examiner.md) · [Contents](../README.md#the-chapters) · Next: [Bibliography](11-bibliography.md)
