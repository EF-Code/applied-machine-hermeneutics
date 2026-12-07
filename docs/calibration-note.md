# Research note: calibrating predictions of interventions

An evaluation of an explanation should specify which evidence it can see. A method allowed to perturb a model is solving a different problem from one limited to observing how the model normally behaves.

In the [Mechanism Twins blinded experiment](https://github.com/EF-Code/mechanism-twins/blob/main/docs/blinded-interventions.md), the exposed activations of the test models had six dimensions, but ordinary examples varied along only five. Ordinary activations and scores did not fully constrain what the model would do when tested outside that subspace. Across two seeds, fitting a linear predictor with 32 target-specific interventions reduced prediction error relative to using ordinary examples alone. A learned nonlinear correction did not consistently beat that calibrated linear baseline.

The result is about predicting the effects of specified changes in a synthetic setting. It neither identifies a unique internal mechanism nor tests whether a human can use the explanation.

## Protocol consequence

Report the type and size of the evidence budget alongside the score. Include an observational baseline and a simple baseline given the same calibration interventions. If methods use additional unpatched model queries, count those separately. Reserve new interventions for scoring, and distinguish a failure of the prediction method from a lack of information in the permitted evidence.
