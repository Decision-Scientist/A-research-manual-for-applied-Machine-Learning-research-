# Why design comes first

An experiment answers a question only if the question was fixed before the run. Most of what makes a paper or thesis worth a degree is decided before and after the experiments: in choosing the question, checking the result, and communicating the argument. This chapter explains why, and how to notice when your effort is going to the wrong place.

This chapter is the manual's own argument, not a summary of published sources.

## The four stages of a result

| Stage | What it produces | If you skip it | What AI tools change |
| --- | --- | --- | --- |
| **Design** | A question, a claim, and the result that would refute it | Runs that cannot be interpreted; components added because a score moved | They suggest options. Choosing which claim to stake is still yours |
| **Execution** | Code, runs, tables | Nothing to check | They make this stage much cheaper and faster |
| **Verification** | Confidence that the number is real and means what you think | A bug, test data that reached training, or random variation, presented as a finding | They help you look. Deciding what counts as enough evidence is still yours |
| **Communication** | A compressed argument another person can check | Work nobody can evaluate, including your examiner | They draft fluently. Knowing whether the draft is true to your results is still yours |

Execution is the stage that looks most like work, because it fills the day and produces visible output. It is also the stage that is becoming cheapest. A degree does not certify that you ran many experiments. It certifies that you can pose a question, establish an answer, and answer for it in front of others.

## Signs that execution has taken over

- [ ] You have many result tables but cannot state your claim in one sentence.
- [ ] You added a component because the score went up, and cannot say what it does.
- [ ] Your slides list what you did in the order you did it.
- [ ] You plan to start writing when the experiments are finished.
- [ ] Questions in seminar surprise you.
- [ ] When a result is bad, your next step is another run rather than a question about the last one.

If two or more are true, stop running experiments for a day. Write down each claim you want to make and the evidence you have for it. The next chapter, [The why questions](02-the-why-questions.md), gives a table for doing this.

## Hands-on work still matters

None of this says experiments are unimportant. Running and debugging your own experiments is how you build intuition for what a model does, and good design depends on that intuition. The problem is order and proportion: a run teaches little when you have not first said what you expected to see.

## Three habits that move the balance

1. **Write the expectation before the run.** Ten minutes: the claim, the expected result, the result that would refute it. After the run, write one sentence on what it changed.
2. **Draft the paper in week one.** Write the abstract and the empty main table, with the direction you expect in each cell. The gaps you see are your experiment plan.
3. **Report claims, not chronology.** A seminar report says: the claim, the evidence, what changed since last time, and the weakest point in your evidence. What you did on which day belongs in your notes.

### A one-week audit

For one week, note each day roughly how many hours went to each of the four stages. Bring the totals to your next meeting. There is no correct ratio, but a week with almost nothing outside execution is worth discussing.

## Communication is part of the research

Writing is not packaging applied to finished work. Stating a claim in one sentence is often the moment you find that the evidence does not cover it. An explanation that a labmate outside your topic cannot follow is usually an argument with a missing step, not a listener with a gap. Treat every seminar report as a rehearsal of the final defense.

## What stays with you

AI tools can already write code, propose experiments and draft text, and they will get better at all three, including design. What they do not take over is responsibility. Someone has to decide that this claim is worth making, judge that the evidence is enough, and stand in front of an examiner and answer for it. The rest of this manual trains that.

---

[Contents](../README.md#the-chapters) · Next: [The why questions](02-the-why-questions.md)
