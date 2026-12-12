# Applied Machine Hermeneutics: research program

**Applied Machine Hermeneutics is a proposed science of understanding
artificial minds.** Its aim is to diagnose, explain and deliberately change
the computational mechanisms that produce an AI system's reasoning and
behavior. “Mind” here names a system that can represent information and
perform inference; the program does not presuppose consciousness or
human-like cognition.

Neuroscience offers an analogy in method: distinguish a measurement from a
causal explanation, test competing accounts by perturbing the system, and
check whether a local result survives a change of task or conditions.
Artificial systems provide different experimental access. Investigators can
copy a checkpoint, replay identical inputs, measure its computational state,
and replace selected computations. This access improves experimental
control, but does not itself establish that an intervention is realistic or
that its explanation is unique.

## Three lines of work

| Area | Question | Product |
|---|---|---|
| Mechanistic interpretability | Which representations and computations produce this behavior under stated conditions? | A mechanism hypothesis that predicts responses to new interventions. |
| AI safety | When does the system rely on an unreliable shortcut, and what else changes when we intervene? | Failure boundaries, side-effect measurements, and controls for false assurance. |
| Cognitive engineering | Can a targeted, reversible change produce the intended behavior without impairing other capabilities? | An evaluated intervention with a cost model, regression tests and a rollback path. |

These disciplines already have independent research traditions. The
integration proposed here is methodological: a causal account should guide
an engineering change, and the resulting change should be tested for both
its intended mechanism and its unintended effects. This is not a claim of
priority over mechanistic interpretability, safety or causal modeling.

## What qualifies as evidence

Distinguish behavioral performance, causal fidelity and human transfer.
A correct answer does not establish its mechanism. A successful intervention
can support a mechanism claim locally without establishing a complete
algorithm. A correct mechanistic explanation does not establish that a human
can use it. The [evidence protocol](evidence-protocol.md) treats those as
independent questions.

For each case, pin the artifact and the access allowed, record rival
hypotheses and predictions, measure baseline numerical noise, and intervene
with matched controls. Keep model selection, intervention selection and
confirmation data separate. Publish failures and regressions alongside gains.
When multiple explanations fit, report that ambiguity instead of choosing
one by aesthetics or plausibility.

## Initial testbeds

- [Mechanism Twins](https://github.com/EF-Code/mechanism-twins) provides
  systems where rival mechanisms can agree on ordinary inputs and differ
  on interventions. It tests whether the measurement procedure can
  recover distinctions deliberately placed in the system.
- [ZetaReplay](https://github.com/EF-Code/zeta-replay) is a separate research
  project developing an autonomous mathematical researcher. Lean supplies
  an external criterion for proof validity, without explaining the model's
  decisions. The [first proposed language-model case](zetareplay-case-protocol.md)
  uses that distinction to separate an answer-format effect from a change
  in mathematical tactic selection.

Related methodological work includes [causal abstraction](https://www.jmlr.org/papers/v26/23-0058.html)
and [the sensitivity of activation-patching results to methodology](https://proceedings.iclr.cc/paper_files/paper/2024/hash/06a52a54c8ee03cd86771136bc91eb1f-Abstract-Conference.html).
The program should be judged by its ability to make and validate specific,
falsifiable explanations, not by the breadth of its definition.
