# Working with AI

Use AI tools as much as you like, at every stage. The one thing you cannot hand over is the answer to "why". When an AI proposes a method, writes code or drafts a paragraph, the reason behind it has to end up in your own head, short enough to say at a whiteboard. This chapter shows how to get it there.

This question sits above the eight why questions, because it applies to every one of your answers: which parts did you verify yourself, and can you explain them without help?

## Three rules

1. **AI use is welcome.** Searching, coding, drafting and rehearsing all go faster with it. Nothing in this manual asks you to avoid it.
2. **You are responsible for every claim, number, figure and reference**, whoever or whatever produced the first version.
3. **"The AI suggested it" says where something came from. It never says why you kept it.**

## Where an idea came from, and why you kept it

An examiner rarely cares where an idea came from. A paper, a senior student, an AI and a lucky guess are all acceptable sources. What the examiner asks is whether you can justify the choice. So "AI introduced me to this method" is honest, but it answers a question nobody asked and leaves the real one open.

| What a student says | Why it falls flat | What to say instead |
| --- | --- | --- |
| "AI introduced me to this method." | It gives the source, not the reason | "I needed a method that handles P under constraint C. Of three candidates, this one fits because of R. I found it through an AI search and then read the paper." |
| "I used AI for this part." | The examiner cannot tell whether you understand the part | "This module does X. I checked it by hand on a five-node graph. The code was drafted with AI." |
| "The AI said this baseline is standard." | An authority is not evidence | "Papers A and B on this task both use it, and it is the strongest non-graph method I found." |

## What you can delegate, and what you must be able to say

| Kind of work | Can AI do it? | What stays with you |
| --- | --- | --- |
| Long detail that can be checked: code, derivations, literature search, formatting | Yes | How it was checked: a test, a hand example, the opened paper |
| Choices: this problem, model, baseline, dataset, metric | It can propose | The reason, in two or three sentences, without notes |
| Claims: what the results show | It can draft | Whether each sentence matches your tables |

Almost every choice in a thesis is simple enough to explain in a few sentences. If you cannot compress a choice to that size, you either do not understand it yet or it was not made for a reason.

Rarely, an argument is too long for anyone to hold in mind. Then what you must be able to explain is how it was verified. The clearest case so far came on 20 November 2026, when the mathematician Levent Alpöge announced a proof of the Riemann hypothesis, found with the AI model Claude and released as about 17 million lines of formal proof for the Lean proof checker.

Nobody can read 17 million lines. The proof's correctness rests on machine checks that several mathematicians ran independently and [published](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/). Within a week, people working with AI tools had produced a formal proof more than fifty times shorter and a 45-page outline for human readers. The outline was still a draft on 3 December 2026.

So even at this extreme, two duties remained: to say how the result was verified, and to compress the reasoning to a size people can follow. A thesis is nowhere near this extreme, so for you both duties are light, and both are yours.

## Worked case: you ask an AI to find a method

You describe your problem, and the AI names a model. If you stop there, the first "why this model?" in seminar has no answer. Six steps close the gap, and they take about an hour.

1. **Ask with the why built in.** Use the first prompt below, so the reply already contains reasons, alternatives and sources.
2. **Ask what would beat it.** Which simpler method competes, and when does that one win?
3. **Open the paper.** Confirm that it exists and that it says what the AI said. AI tools sometimes invent references.
4. **Write three sentences in your own words:** "My problem needs \_\_\_. This method provides it because \_\_\_. I rejected \_\_\_ because \_\_\_."
5. **Put it in the ledger.** If the choice supports a claim, the rejected alternative becomes a baseline or a control.
6. **Say the three sentences aloud without notes.** If you cannot, go back to step 1 and ask more.

## Prompts that return reasons

A prompt that asks only "what should I use?" gets a name. A prompt that asks for reasons gets material you can defend. Adapt these.

To choose a method:

```text
I need a method for [task] on [data]. My constraints are [...].
Give me three candidates. For each one:
1. What does it assume about the data?
2. Why would it fit or not fit my case?
3. What is its simplest competitor, and when does that competitor win?
4. Which paper introduced it? Give title, authors, year and venue,
   so that I can check it.
Then say which one you would pick, and what experimental result would
show that the pick was wrong.
```

To understand code you did not write:

```text
Explain this function step by step. Then give me a very small input
whose correct output I can compute by hand, so that I can test it.
```

To test your own explanation:

```text
I will explain in three sentences why I chose [method].
Tell me which step of my reasoning is weakest and ask me one follow-up
question. Do not rewrite my explanation.
```

## Slides and papers

An AI tool asked to "make slides from my notes" will produce a polished deck whatever the notes contain. Where your material has a hole, it writes something smooth over it. The result looks finished and is not in academic form. Six habits prevent this.

1. **Give it the ledger and the objective**, not only notes. They carry the structure.
2. **Say what the document is and who will read it:** a seminar progress report for researchers who will ask why.
3. **Tell it to use only what you gave it**, to mark what is missing, and to fill nothing in.
4. **Ask for an outline first**, check it, and only then ask for full text or slides.
5. **On your own draft, ask for comments, not a rewrite.** Finish by asking for contradictions and for terms whose meaning changes between sections.
6. **Leave design for last.** Plain slides with the right content beat beautiful slides with gaps.

This manual gives no full template for slides or papers. Ready-made prompt collections exist and are listed at the end of this chapter. Most of them polish a finished text, so use them after the content is right. Habits 3 and 5 are taken from those sources.

## Installing AI output in your own head

Reading a fluent explanation feels like understanding it. The test is whether you can produce the explanation yourself. Before a seminar, for every part where AI helped:

- [ ] Explain it aloud with the screen off.
- [ ] Run each module on a small example that you worked out by hand.
- [ ] Open every paper you cite, and check that it supports your sentence.
- [ ] Re-run the main result once from a clean copy of the code.
- [ ] Let the AI examiner (see that chapter) question you on it.

These checks are for anything that enters your ledger, your slides or your paper. A quick exploratory run needs only enough checking to decide what to try next.

## Keep an AI-use log

A few lines per week are enough. The log answers "how did you use AI?" in seminar, and it is what a conference disclosure statement asks for.

| Date | Task | Tool | What it produced | How I verified it |
| --- | --- | --- | --- | --- |
| 12 Nov | Find candidate models for sparse traffic data | Chat assistant | Three candidates with papers | Read the method section of all three; one paper did not match the description and was dropped |
|  |  |  |  |  |

## If someone asks "Did you use AI?"

Say yes, say for what, and say how you checked. For example: "Yes. I used it to search for candidate methods and to draft the data loader. I read the papers it found and tested the loader on a small graph." There is nothing to hide and nothing to apologise for. The answer becomes weak only when the checking is missing.

## Tools that review or run your work

Two kinds of tool released in 2026 go beyond a chat assistant. Both were checked on 3 December 2026 from their official pages and news reports, not by using them.

| Tool | What it does | How it fits this manual | Limits |
| --- | --- | --- | --- |
| [Deep Review](https://research.google/blog/analyzing-technical-documents-with-deep-review/) (Google Research, public since 14 October 2026) | Reads a paper or technical document and returns a written review of logical gaps, mathematical errors, unsupported claims and missing related work. Two free reviews a week | A second examiner for a finished draft. It checks whether the document's argument holds together | It sees only the document. It cannot know which experiments you never ran or what your objective should have been. Its pilot ran at four computer science conferences. Google states that uploads are not used to train its models and are stored for one year |
| [Claude Science](https://www.anthropic.com/news/claude-science-ai-workbench) (Anthropic) | A research workbench that runs on the lab's own machines and produces figures and manuscripts together with the code that created them | Every result is traced to its code, which is the record the ownership checks ask for | It records how a result was produced. It does not make you able to explain why you chose the method. Its launch material centres on the life sciences |

Use a reviewing tool after the AI examiner in this manual, not instead of it. The examiner rehearses you; a reviewer checks the document. Before uploading an unpublished draft to any outside service, ask your supervisor, as the university guideline below requires care with unpublished and confidential material.

## Rules that apply to you

- **Science Tokyo's guideline on generative AI** does not ban AI use. Find the current version on the university's [Major initiatives and policies](https://www.isct.ac.jp/en/001/about/policies) page, which links an English PDF. The Japanese and English versions are both dated 5 September 2025 and agree on the points below. It states that the user bears final responsibility for the output and must check its accuracy. It calls handing over a task that needs your own thinking, and accepting the result unchecked, unacceptable. It also says not to enter confidential or personal information into external AI services. Ask your supervisor before entering unpublished results.
- **Conferences and journals differ, and their rules change every year.** Check the current policy of your target venue before you submit.
- The guideline itself suggests a habit this chapter relies on: ask the AI for its sources and why it used them, then check that each source exists.

## What published guidance says

These sources agree with the three rules above. Each was checked again on 3 December 2026 at the level of its official page or abstract.

| Source | Point |
| --- | --- |
| [NeurIPS 2025 policy on large language models](https://neurips.cc/Conferences/2025/LLM) | Any tool may be used; authors answer for the whole paper, including text, figures and references |
| [ICML policy on generative AI for authors](https://icml.cc/Conferences/2027/UseOfGenerativeAIByAuthors) | Use is permitted; substantive use must be disclosed; authors remain fully responsible; an AI system cannot be an author |
| [Ansari, arXiv:2602.05930](https://arxiv.org/abs/2602.05930) | Analyses 100 invented citations found in 53 papers accepted at NeurIPS 2025, all of which had passed peer review |
| [Messeri and Crockett, Nature 2024](https://www.nature.com/articles/s41586-024-07146-0) | AI tools can leave researchers believing they understand more than they do |
| [Lee et al., CHI 2025](https://doi.org/10.1145/3706598.3713778) | In a survey of 319 knowledge workers, more confidence in the AI went with less critical thinking, and more confidence in oneself went with more |
| [Binz et al., PNAS 2025](https://doi.org/10.1073/pnas.2401227121) | Four groups of scientists debate the role of language models in science; their positions include transparent attribution and keeping humans responsible for the direction of research |

NeurIPS is the Conference on Neural Information Processing Systems; ICML is the International Conference on Machine Learning; CHI is the ACM Conference on Human Factors in Computing Systems; PNAS is the Proceedings of the National Academy of Sciences.

## How working researchers use AI

These are first-hand guides and accounts, not rules. None was written for graph machine learning. Each was checked on 2 or 3 December 2026 through an automatic summary of the page, so open the source before you rely on a detail.

| Source | From | What to take | Limits |
| --- | --- | --- | --- |
| [Etingof, "Use of AI in mathematical research: A guide for young mathematicians"](https://math.mit.edu/~etingof/aiuse.pdf) (May 2026, about 12 pages) | Massachusetts Institute of Technology, mathematics | Keep up with the mathematics in everything you discuss with AI. Do not give AI the exercises your advisor set for you. Ask for comments on your draft, not a rewrite. Tell a second model that a proof came from AI and ask it to find mistakes | About proofs, not experiments |
| [Harris, "How to collaborate with AI"](https://www.thetransmitter.org/neuroscientists-using-ai/how-to-collaborate-with-ai/) (The Transmitter, 19 January 2026) | University College London, neuroscience | Turn the question into proposals that can be checked, fix an automatic score, then let the AI iterate. People still set the objective and judge whether the result means anything | Works only where the score can be fixed in advance. Compare "The objective comes first" in this manual |
| [Bridgeford et al., "Ten Simple Rules for AI-Assisted Coding in Science"](https://arxiv.org/abs/2510.22254v2) (arXiv:2510.22254, 2025) | Seven authors at Stanford, Princeton, the University of California, Irvine and two other universities | Learn the domain before you write code. Keep the framing of the problem for yourself. Write tests first, and watch for AI that edits the tests to make them pass. Do not trust an AI's report that the code works; test it yourself | Read at the level of its ten rule titles and their summaries |
| [Hotinli, "Using LLMs for research"](https://selimhotinli.github.io/workflow/) (York University lecture, 2026) | Perimeter Institute, physics | Let AI help on work that loops and can be checked. Agree on a plan before it writes anything. Keep a record of what it read, changed and tested. Look hardest at headline numbers | No prompt text |
| [Tan, "Tips on leveraging AI for empirical research"](https://lesswrong.com/posts/f4WZ7dde8KAYHfeif/tips-on-leveraging-ai-for-empirical-research) (LessWrong, 6 July 2026) | Personal post; affiliation not stated | Coding agents that run machine learning experiments from start to finish. One write-up per result, led by the result. Check a result in depth once other work depends on it | Assumes cloud machines and agent tools. Its light checking suits exploration. A result that enters your ledger needs the full check |
| [Song et al., "PaperOrchestra"](https://arxiv.org/pdf/2604.05018) (arXiv:2604.05018, 2026) | Google | The published prompts of a system that writes a paper from an idea summary and an experiment log. They tell the model to use only the supplied material, to cite only verified papers, and to limit claims to the datasets in the log | The authors report that human-written papers remain better and that generated figures can contain errors. About 70% of the text was checked |
| [awesome-ai-research-writing](https://github.com/Leey21/awesome-ai-research-writing) (GitHub collection) | Collected from researchers at industry labs and Chinese universities | Seventeen prompts. Most translate, polish, shorten or lengthen text. Three go further: a final check for contradictions and shifting terms, an analysis of result tables that may use only the numbers supplied, and a reviewer-style report on a whole paper that checks baselines, ablations and whether each claim is verified | Mostly language polish. Written in Chinese. The reviewer prompt does for a finished paper what the [AI examiner](09-ai-examiner.md) chapter does for you in rehearsal |

None of these gives a template for designing or defending a machine learning experiment. That part is this manual's own.

The worked case, the prompts and the delegation table are this manual's own proposals.

---

Previous: [Why a graph?](03-why-a-graph.md) · [Contents](../README.md#the-chapters) · Next: [Floor](05-floor.md)
