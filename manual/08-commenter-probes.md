# Commenter probes

These thirteen questions locate a missing ledger row without requiring knowledge of the presenter's subfield. They are for faculty, seniors and fellow students commenting in seminar, and for students to rehearse against.

| # | Probe | A good answer sounds like | Silence or a vague answer means | Follow up in |
| --- | --- | --- | --- | --- |
| 1 | State your claim in one sentence without your method's name. | A property and a scope: "On task T, doing X improves Y." | The work is a system description, not yet a claim | [The why questions](02-the-why-questions.md) (the ledger) |
| 2 | Which number on which slide is the evidence for it? | Points at one table cell | Claim and experiments are not connected | [The why questions](02-the-why-questions.md) (the ledger) |
| 3 | What result would have made you abandon this claim? | Names a concrete outcome | The claim is not falsifiable as stated | [The why questions](02-the-why-questions.md) (the ledger) |
| 4 | If I delete component X, which row tells me what happens? | Points at an ablation row | The component is unjustified | [Lookup manual, entry 3](06-lookup-manual.md#3-design-why-each-component) |
| 5 | Is this component required, given simpler alternatives? | "We replaced it with S and lost d points." | Complexity may be decorative | [Lookup manual, entry 3](06-lookup-manual.md#3-design-why-each-component) |
| 6 | What is the simplest thing that could work, and how close does it get? | A trivial or graph-free baseline with its number | The baseline set is too kind | [Lookup manual, entry 4](06-lookup-manual.md#4-comparison-why-these-baselines) |
| 7 | How many configurations did you try for the baseline, and for yours? | Two similar numbers | The gain may be tuning effort | [Lookup manual, entry 4](06-lookup-manual.md#4-comparison-why-these-baselines) |
| 8 | How much does the number move if only the seed or split changes? | A standard deviation | The gain cannot be told from noise | [Lookup manual, entry 6](06-lookup-manual.md#6-attribution-why-believe-the-gain-is-real) |
| 9 | Did the test set inform any choice? | A clear "no", with the selection procedure | Possible leakage | [Lookup manual, entry 6](06-lookup-manual.md#6-attribution-why-believe-the-gain-is-real); [Floor](05-floor.md) |
| 10 | Is this sentence a measurement or an explanation? | "Explanation. We test it by ..." or "it is a hypothesis" | Story presented as finding | [Lookup manual, entry 7](06-lookup-manual.md#7-mechanism-why-does-it-work) |
| 11 | On what kind of data should this not work, and did you try it? | A named setting and a result | Scope is unknown | [Lookup manual, entry 8](06-lookup-manual.md#8-boundary-where-does-it-fail) |
| 12 | What would count as solving this problem, and within what limits? | A criterion, a budget, and who sets them | The objective was never fixed, so any result can be called a success | [Lookup manual, entry 1](06-lookup-manual.md#1-problem-why-this-problem-and-what-would-count-as-solving-it) |
| 13 | What happens if you remove the graph, or shuffle its edges? | Two numbers from a table | Nobody knows whether the graph contributes | [Why a graph?](03-why-a-graph.md) |

## Which probes at which stage

- **Early reports** (idea, first results): 1, 3, 6, 12. They shape the experiment plan while it is cheap to change.
- **Middle reports** (method stabilizing): 4, 5, 7, 8, 13.
- **Final drafts**: 2, 9, 10, 11, then whichever row is still empty.

## The follow-up rule

After any answer, ask one of two things: "How do you know?" or "What would you see if that were false?" Two levels down is where preparation shows. Stop there; the aim is to find the empty row, not to win.

## Phrasing

Ask for the row, not for a confession. "Which table shows that?" gets better information than "You did not test that, did you?"

---

Previous: [Reading a paper](07-reading-a-paper.md) · [Contents](../README.md#the-chapters) · Next: [AI examiner](09-ai-examiner.md)
