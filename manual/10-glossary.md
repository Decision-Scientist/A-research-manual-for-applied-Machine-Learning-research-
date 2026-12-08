# Glossary

These are the working words of this manual, in alphabetical order, with one line each. The last column says where the word is explained in full.

| Word | Meaning in this manual | Explained in |
| --- | --- | --- |
| Ablation | Removing or replacing one part of your method to measure what that part contributes | The why questions; Lookup manual, entry 3 |
| Baseline | An existing or simpler method that you run for comparison | Lookup manual, entry 4 |
| Budget | A limit the solution must respect, such as time per prediction, memory or number of labels. It is part of the objective | The why questions |
| Ceiling | The result of a method that is allowed to break one of your constraints. Report it to show what the constraint costs. It is not a rival you must beat | The why questions; Lookup manual, entry 4 |
| Claim | One sentence saying what is true, with its scope: task, datasets, setting | The why questions |
| Control | A comparison run that rules out another explanation for your result. Baselines and ablations are controls | The why questions; Why a graph? |
| Device graph | A graph built as a computing tool, for example from nearest neighbours in feature space. It claims nothing about the domain | Why a graph? |
| Floor | The least a thesis must show | Floor |
| Homophily, heterophily | In a homophilous graph, linked nodes tend to share a label. In a heterophilous graph they tend to differ | Lookup manual, entries 2 and 5 |
| Hyperparameter | A setting you choose before training, such as the learning rate or the number of layers | Lookup manual, entry 3 |
| Leakage | Information from the test data reaching training or any design choice. It makes results look better than they are | Floor; Lookup manual, entry 6 |
| Ledger | The table that keeps each claim beside its evidence, the result that would refute it, and its controls | The why questions |
| Loss, metric, objective | The loss is what the model optimizes. The metric is what you report. The objective is what someone wants | The why questions |
| Objective | What you want more of, together with what you may not exceed | The why questions |
| Oracle | A model that is given information the real method will not have. It serves as a ceiling | Reading a paper |
| Seed | The number that fixes the random choices in a run. Results differ between seeds, and that spread is the noise a gain must exceed | Lookup manual, entry 6 |
| Shuffled graph | Your graph with its edges rewired at random, while each node keeps its number of neighbours | Why a graph? |
| Split | The division of the data into training, validation and test parts | Lookup manual, entries 5 and 6 |
| Target | What a good conference paper shows, beyond the floor | Floor |
| Transductive setting | Training on a graph that already contains the test nodes, with their labels hidden | Floor |
| Trivial baseline | The simplest rule for a task, such as the last value or the most common class | Lookup manual, entry 4 |
| Tuning budget | How many settings you try when tuning a method. Give every method the same | Lookup manual, entry 4 |
| Validation set | Data used to choose hyperparameters and when to stop training, kept apart from the test set | Floor |
| Whiteboard check | Explaining a part aloud from memory, with the screen off | Working with AI |

If a word you needed is missing, tell whoever maintains this manual.

---
[Back to the start](../README.md)
