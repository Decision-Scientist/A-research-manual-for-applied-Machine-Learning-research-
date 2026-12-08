# Bibliography

These are free guides to doing and writing machine learning (ML) research that you can read alongside this manual. The sources behind individual chapters are listed in those chapters: [The why questions](02-the-why-questions.md), the [Lookup manual](06-lookup-manual.md), [Why a graph?](03-why-a-graph.md), [Working with AI](04-working-with-ai.md) and [Reading a paper](07-reading-a-paper.md) each carry their own references.

None of these guides covers the objective with its constraints, the "Why a graph?" question, or ownership of AI-assisted work. For those, this manual and the papers cited in its chapters are the sources.

Every link was opened again on 3 December 2026. The English guides were read through a tool that returns a digest of each page, so the notes below reflect a careful skim, not a line-by-line reading. The two longest (the Tuning Playbook and Raschka) were covered to about three quarters. The Japanese guides were checked for author, title and table of contents.

## Where to start

1. **Lones**, whole, once. It is 36 short do and don't items and the closest thing to a general student guide.
2. **Karpathy**, before your first training run.
3. **The Tuning Playbook**, only the section "A scientific approach to improving model performance".
4. **Foerster** when you start writing, and the **ICML checklist** before you submit.

The rest are for when a particular question comes up.

## Research method and experiments

| Guide | Length | What it gives you | What it leaves out, or where to be careful |
| --- | --- | --- | --- |
| Lones, [How to avoid machine learning pitfalls: a guide for academic researchers](https://arxiv.org/abs/2108.02497) | 36 short items | Do and don't items across five stages. Think about goals and deployment limits early; talk to domain experts; keep test data out of every choice; evaluate several times; compare fairly by running and tuning all models yourself; test differences statistically; do not generalise beyond your data | No item on ablation. The statistics are aimed at classical ML. Read version 5 (2024); the journal version is in Patterns, doi:10.1016/j.patter.2024.101046 |
| Godbole et al., [Deep Learning Tuning Playbook](https://github.com/google-research/tuning_playbook) (Google, 2023; also [in Japanese](https://developers.google.com/machine-learning/guides/deep-learning-tuning-playbook?hl=ja) on Google's developer site) | Long; read one section | A vocabulary for a fair experiment: the setting you are studying, the settings you must re-tune for each case you compare, and the settings you hold fixed. Three sources of variation: the seed, the search, the data sample. Adopt a change only if it beats the noise between runs and is worth its added complexity | Written for getting the best performance, not for defending a claim. Says little about keeping the test set untouched |
| Karpathy, [A Recipe for Training Neural Networks](https://karpathy.github.io/2019/04/25/recipe/) (2019) | About 3,000 words | How to catch bugs that fail silently: inspect the data by hand; start with the simplest model; fix the seed; check the loss at the start; overfit a tiny batch; compare with a model that sees no input; add one thing at a time and predict its effect first | An engineering routine, not a guide to research claims. Follow Lones on test data |
| Schulman, [An Opinionated Guide to ML Research](https://joschu.net/blog/opinionated-guide-ml-research.html) (2020) | About 2,300 words | Choosing problems: start from a goal you want to reach, not from a paper you want to improve. Judge a small gain by how much complexity it costs. Keep a daily notebook and review it every week or two | Nothing on baselines or evaluation. It advises general solutions not tied to one domain, which pulls against applied work |
| Raschka, [Model Evaluation, Model Selection, and Algorithm Selection in Machine Learning](https://arxiv.org/abs/1811.12808) | About 48 pages; a reference | Holdout, cross-validation, bootstrap and nested cross-validation, and statistical tests for comparing models | Classical ML on small data. Deep learning is barely covered and graph data not at all. The tests assume independent samples, which linked nodes are not |

## Writing and presenting

| Guide | Length | What it gives you | What it leaves out, or where to be careful |
| --- | --- | --- | --- |
| Foerster, [How to ML Paper - A brief Guide](https://docs.google.com/document/d/16R1E2ExKUCP5SlXWHr-KzbVDx9DBUclra-EbU8IB-iE/) | About 3,000 words | An abstract in four steps: what and why, why it is hard, how you solve it, how you verify it. Every rival method that applies becomes a baseline, or you explain why not. Avoid adjectives and broad claims | It calls its own rules conventions, to be broken with a reason |
| Nanda, [Highly Opinionated Advice on How to Write ML Papers](https://www.alignmentforum.org/posts/eJGptPbbFPZGLpjsp/highly-opinionated-advice-on-how-to-write-ml-papers) (2025) | About 9,000 words | A paper is one to three claims with evidence. Scope each claim to its evidence; attack your own result before others do; separate what you predicted before the experiment from what you concluded after. Write by compressing first, then expanding in stages with feedback. Endorses language models for literature search and first drafts | Written from one subfield (interpretability) and aimed at truth more than acceptance. Some structural advice, such as dropping the conclusion, does not fit a thesis |
| Langley, [Crafting Papers on Machine Learning](https://icml.cc/Conferences/2000/craft.html) (ICML 2000) | About 12 to 15 pages | State your goals and the criteria readers should judge by. Tie measures to goals. Go beyond benchmark contests: use synthetic data to vary one factor, remove components to see what each does, report learning curves. Give limitations with possible remedies | Benchmarks and metrics are of its time. Nothing on code release or variation between seeds |
| [ICML Paper Writing Best Practices](https://icml.cc/Conferences/2022/BestPractices) | About 1,500 words | A checklist: state the claims, show how results support them, say which question each experiment answers, describe seeds and number of runs, report variation, report how many hyperparameter values were tried | Items only, without explanation. No item on baselines |

## In Japanese

| Guide | What it covers |
| --- | --- |
| 高橋大志 (Hiroshi Takahashi, NTT), [機械学習の研究者を目指す人へ](https://takahashihiroshi.github.io/contents/for_ml_beginners.html) | A reading path for students: programming, mathematics, basic algorithms, how to survey papers, how to make slides and write papers |
| 西川仁 (Hitoshi Nishikawa), [研究の進め方](https://www.slideshare.net/hitoshin/ss-97378498) (slides, 2018) | For students new to a lab: how to run progress meetings, what a progress report contains, basic reading |
| 松尾ぐみ (Matsuo group, University of Tokyo), [archived group page](http://ymatsuo.com/japanese/matsuogumi.html) | Advice on research practice, literature survey and paper writing, including the well-known 論文の書き方 notes. The page is marked as past information |
| 金澤輝代士 (Kiyoshi Kanazawa), [ネイチャーに学ぶ科学英語論文の書き方](https://www.sk.tsukuba.ac.jp/~kiyoshi/pdf/NatureWriting3.pdf) (lecture slides, part 3 of a series, 2021) | Reading and writing papers by their building blocks, with a template of questions to ask at seminars |

The lab's own reading lists are linked from the [README](../README.md).

---

Previous: [Glossary](10-glossary.md) · [Contents](../README.md#the-chapters)
