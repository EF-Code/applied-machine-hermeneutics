# Research note: calibrating predictions of interventions

An evaluation of an explanation should specify which evidence it can see. A method allowed to perturb a model is solving a different problem from one limited to observing how the model normally behaves.

In the [Mechanism Twins blinded experiment](https://github.com/EF-Code/mechanism-twins/blob/main/docs/blinded-interventions.md), the exposed activations of the test models had six dimensions, but ordinary examples varied along only five. Ordinary activations and scores did not fully constrain what the model would do when tested outside that subspace. Across two seeds, fitting a linear predictor with 32 target-specific interventions reduced prediction error relative to using ordinary examples alone. A learned nonlinear correction did not consistently beat that calibrated linear baseline.

The result is about predicting the effects of specified changes in a synthetic setting. It neither identifies a unique internal mechanism nor tests whether a human can use the explanation.

## Protocol consequence

Report the type and size of the evidence budget alongside the score. Include an observational baseline and a simple baseline given the same calibration interventions. If methods use additional unpatched model queries, count those separately. Reserve new interventions for scoring, and distinguish a failure of the prediction method from a lack of information in the permitted evidence.

## Follow-up: separate the kinds of transfer

A [crossed Colab experiment](https://github.com/EF-Code/mechanism-twins/blob/main/docs/calibration-sweep.md) varied the target's calibration budget from zero to 64 patches and held out tasks and network depth separately. A shared neural correction beat a shared linear correction with matching features in both runs at every pooled budget. The advantage was not universal across conditions, and prediction error was consistently higher on the unseen depth in this setup. This is evidence of transfer between the tested synthetic networks, not proof that the interpreter recovered a unique internal mechanism.

For future evaluations, distinguish new instances of known tasks, unseen tasks on a known architecture, and unseen architectures performing known tasks. Report their intersection separately. A single combined holdout cannot tell which shift caused a failure. Also distinguish labeled interventions on the target from intervention examples used in training the interpreter: a zero-target-calibration result can still depend on substantial training evidence from other targets.
