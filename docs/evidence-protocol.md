# Evidence protocol

An explanation is useful for diagnosis only to the extent that it predicts observations that would be different under credible alternatives. Report what the evidence distinguishes, not more.

## Record a case

1. **Pin the artifact.** Record the revision, task specification, inputs, outputs, and reproduction command.
2. **Name the hypotheses.** Before inspecting the reserved probes, write down the competing explanations and what each one predicts. Include an alternative that would survive ordinary testing whenever feasible.
3. **Declare access.** List admissible input queries, internal measurements, and interventions separately. Record costs and constraints. A conclusion under one access regime need not hold under another.
4. **Choose discriminating probes.** Select probes whose outcomes differ under at least two surviving hypotheses. Include a negative control and record what a null result would mean.
5. **Compare predictions with observations.** Preserve counts, failures, and interventions that did not distinguish anything. If several hypotheses still agree, report the surviving set rather than assigning a unique mechanism.
6. **Test transfer separately.** If the goal is to teach a reader to reason about the artifact, use fresh examples, a scoring rubric, and a suitable comparison group. No observed transfer follows from an automated check.

## Worked case: a rule and its proxy

[Mechanism Twins](https://github.com/EF-Code/mechanism-twins) constructs two models that agree on every permitted observational input. Their predictions cannot distinguish the rule and shortcut hypotheses under that access restriction. Allowing disagreement inputs separates the two pure hypotheses. Allowing a targeted activation patch provides a different piece of evidence: which known channel changes the logit. A mixed-route control shows that the observed class can remain unchanged even when the logit moves.

This is a test of the evidence protocol with known alternatives. It is not evidence that the same explanations can be recovered in an ordinary trained model or that they are unique under a broader family of hypotheses.

## Next question

Can an explanation predict both the direction and magnitude of responses to new interventions after the relevant channels have been hidden or mixed? Keep a baseline that uses only input/output access and state explicitly when that baseline is allowed counterfactual inputs.

See also [Research note: calibrating predictions of interventions](calibration-note.md), which applies this distinction to a held-out test on rotated activations.
