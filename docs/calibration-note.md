# Research note: calibrating predictions of interventions

An evaluation of an explanation should specify which evidence it can see. A method allowed to perturb a model is solving a different problem from one limited to observing how the model normally behaves.

In the [Mechanism Twins blinded experiment](https://github.com/EF-Code/mechanism-twins/blob/main/docs/blinded-interventions.md), the exposed activations of the test models had six dimensions, but ordinary examples varied along only five. Ordinary activations and scores did not fully constrain what the model would do when tested outside that subspace. Across two seeds, fitting a linear predictor with 32 target-specific interventions reduced prediction error relative to using ordinary examples alone. A learned nonlinear correction did not consistently beat that calibrated linear baseline.

The result is about predicting the effects of specified changes in a synthetic setting. It neither identifies a unique internal mechanism nor tests whether a human can use the explanation.

## Protocol consequence

Report the type and size of the evidence budget alongside the score. Include an observational baseline and a simple baseline given the same calibration interventions. If methods use additional unpatched model queries, count those separately. Reserve new interventions for scoring, and distinguish a failure of the prediction method from a lack of information in the permitted evidence.

## Follow-up: separate the kinds of transfer

A [crossed Colab experiment](https://github.com/EF-Code/mechanism-twins/blob/main/docs/calibration-sweep.md) varied the target's calibration budget from zero to 64 patches and held out tasks and network depth separately. A shared neural correction beat a shared linear correction with matching features in both runs at every pooled budget. The advantage was not universal across conditions, and prediction error was consistently higher on the unseen depth in this setup. This is evidence of transfer between the tested synthetic networks, not proof that the interpreter recovered a unique internal mechanism.

For future evaluations, distinguish new instances of known tasks, unseen tasks on a known architecture, and unseen architectures performing known tasks. Report their intersection separately. A single combined holdout cannot tell which shift caused a failure. Also distinguish labeled interventions on the target from intervention examples used in training the interpreter: a zero-target-calibration result can still depend on substantial training evidence from other targets.

## Follow-up: forecasting is not circuit recovery

The [modular-addition transformer experiment](https://github.com/EF-Code/mechanism-twins/blob/main/docs/transformer-transfer.md) separates an executable Fourier control from its learned targets. In the control, replacing the two known product coordinates moved the prediction to the donor's sum, and erasing those coordinates removed the entire logit signal. In the trained targets, a neural interpreter reduced absolute prediction error relative to a feature-matched linear interpreter, but at zero target calibration it was worse at predicting the sign of an intervention in both runs. The observed output regularity did not identify an internal Fourier mechanism in those models.

Record these as separate evidence claims: a designed control can test whether a stated intervention has its intended effect; a learned forecaster can predict some effects without explaining how they arise; and a circuit hypothesis for an independently trained model needs its own localized, discriminating interventions. Report direction and magnitude separately when either could change the conclusion.

## Follow-up: match the intervention, not just its rank

In the [Fourier subspace audit](https://github.com/EF-Code/mechanism-twins/blob/main/docs/fourier-audit.md), removing four directions associated with the modular sum reduced accuracy by roughly 86 points in twelve retrained transformers. A principal-component ablation with the same fit-set edit energy caused almost as much damage. After attention, the principal-component donor swap made the output follow the donor more often. Before the readout, the advantage went the other way. At lower ablation energy, the comparison with random directions also reversed between stages.

This demonstrates why the magnitude of an ablation is not by itself evidence of a unique mechanism. An evidence record should name the edit location, magnitude, matching procedure, and directional prediction that distinguishes the proposed explanation. A stronger next probe would specify a one-operand change and predict a particular shift in the answer, rather than asking only whether performance falls.

## Follow-up: distinguish directional signal from compositional control

In the [one-operand phase test](https://github.com/EF-Code/mechanism-twins/blob/main/docs/phase-shift.md), reversing a fitted Fourier edit reversed which signed output shift was more frequent. Yet the edit rarely produced the exact requested sum, lost to a per-example norm-matched PCA control, and increased the typical circular distance to the requested answer. Whole-token substitutions succeeded throughout; changing only the full value vector at fixed attention succeeded in 56.03% of probes.

An evidence record should separate a directional association, exact counterfactual success, and error distance. In this setting, the known complex arithmetic reference predicts all three, while the learned value edit only passed the weak directional test. The comparison leaves open where the missing behavior comes from, including changes to attention weights when an operand is replaced.

## Follow-up: preserve interactions when decomposing an intervention

The [key/value audit](https://github.com/EF-Code/mechanism-twins/blob/main/docs/key-value-audit.md) compared isolated and joint changes to one operand. The value-only edit produced the exact shift in 58.27% of probes; the key-only edit did so in 3.35%. The joint edit reproduced ordinary token substitution (99.99%), while adding the two isolated context changes without their mixed term reached 51.66%.

A component can be weak in isolation and still be consequential in combination. Record the isolated, joint, and interaction-omitting interventions when decomposing an effect. Compare a joint replay to a natural reference when possible, and label structural equivalences implied by the architecture as positive controls rather than mechanism discoveries. The [research log](https://github.com/EF-Code/mechanism-twins/blob/main/docs/research-log.md) preserves the chain of questions, results, and limits.

## Follow-up: separate predictive evidence from donor access

The [joint Fourier audit](https://github.com/EF-Code/mechanism-twins/blob/main/docs/joint-fourier.md) predicted edits for operand identities excluded from the activation fit. At matched key and value edit norms, the Fourier predictor produced exact shifts on 6.73% of probes versus 2.65% for a principal-component interpolation baseline. It did not improve mean circular error against that baseline. A second principal-component control that could read the actual donor activation reached 16.58%, compared with 15.28% for its matched Fourier counterpart. Full replay reached 100%.

Record what each method can read when it constructs an edit, and whether normalization itself depends on privileged evidence. Report predictive comparisons separately from geometric controls that read the donor. An exact-hit gain can coexist with larger errors on other examples; neither a directional signal nor a win over one baseline establishes compositional control.

## Follow-up: measure exact hits and error at the same edit size

The [periodic-kernel comparison](https://github.com/EF-Code/mechanism-twins/blob/main/docs/periodic-kernel.md) gave both rank-four predictors the same fit and validation identities and evaluated twelve candidates per method. Fourier's native edits produced more exact primary shifts than the kernel, but larger mean circular error. At matched key and value norms, exact rates nearly tied (7.89% versus 7.78%); the additional-offset comparison favored the kernel. Four of the twelve targets had imperfect arithmetic accuracy, and the full-replay reference captured that limitation.

Report native and normalized edits separately. A norm shared between competing edits does not establish either method's behavior at a fixed deployment scale. Include a primary target-quality rule or explicitly report all fits and a clearly labeled quality sensitivity analysis. A more frequent exact hit is not sufficient if other counterfactuals are pushed farther from the requested result.

## Follow-up: prescribe magnitude independently of the candidates

The [fixed-scale audit](https://github.com/EF-Code/mechanism-twins/blob/main/docs/fixed-scale.md) set key and value magnitudes using fit-token activation differences, then tested twelve new transformer fits. With half the reference norm, Fourier increased exact primary shifts (4.16% versus 2.31% for the periodic kernel), but did not reduce average circular error. At the full reference norm, replacing only the direction with the actual donor displacement reached 76.09%, versus 4.70% for the fitted Fourier direction. Full replay reached 97.80%; nine fits were exact on the full arithmetic grid.

A strong causal reference can diagnose what a fitted explanation is missing without being a competing predictor. Record its privileged evidence, separate edit direction from magnitude, and require both the desired output change and acceptable error elsewhere. The [research synthesis](https://github.com/EF-Code/mechanism-twins/blob/main/docs/research-log.md#synthesis) documents why this experiment series does not identify a unique learned circuit.

## Follow-up: report abstention and residual error together

The [selective intervention audit](https://github.com/EF-Code/mechanism-twins/blob/main/docs/error-calibration.md) reserved labeled outcomes from one set of operand identities for edit-strength calibration, then evaluated held identities. Across twelve models, the Fourier policy with abstention reduced pooled circular error by 5.1% versus leaving predictions unchanged, editing 17.6% of probes. It improved model-level error in four fits, tied in seven, and worsened one. Its additional gain over one calibrated edit strength was small.

Record the calibration evidence, the fraction of cases edited, how often the edit helped or hurt, and what the system can do when the policy abstains. Score the no-edit reference separately; a reduction relative to a harmful intervention does not itself establish a useful intervention. A retrospective selector supplies an answer-aware ceiling for the observed action menu, not an attainable benchmark or causal mechanism.

## Follow-up: distinguish the training objective from held effects

The [output-risk experiment](https://github.com/EF-Code/mechanism-twins/blob/main/docs/intervention-aware.md) optimized compact key/value directions directly against the frozen transformer's predicted circular error. With equal fixed edit size, exact shifts increased from 4.67% to 6.28% relative to activation least squares, but mean circular error rose. The tuning-based policy improved on no edit in one checkpoint and tied in eleven. All 48 exact primary shifts from that policy came from one checkpoint.

Record which interventions expose output labels to the learner. Report fit loss, held output error, edit coverage, and paired checkpoint effects separately. A pooled gain dominated by one checkpoint does not establish reliable error reduction or a recovered mechanism.

## Follow-up: test whether context adds useful information

The [context-conditioned audit](https://github.com/EF-Code/mechanism-twins/blob/main/docs/context-conditioned.md) kept trainable editor parameters and edit size fixed, then compared aligned context with no context and shuffled context. On the double holdout, aligned context reduced pooled error versus both edited controls, but produced only one more exact shift than the shared editor and more than doubled error versus no edit. Scrambling the fitted editor's input only at test preserved the pooled exact-hit count. These are different controls for training and inference.

An evaluation of context-sensitive explanations should separate context that changes the model's mechanism from context that could help predict an approximate intervention. Hold out context and edited identities separately. Require useful absolute performance, not just an improvement over another harmful edit.

## Follow-up: distinguish representation capacity from predictive evidence

The [rank-and-evidence audit](https://github.com/EF-Code/mechanism-twins/blob/main/docs/rank-evidence.md) compared held donor projections and fit-only predictions in the same PCA spaces. At rank 16 and the larger fit budget, native donor projections reproduced the exact counterfactual in 61.02% of probes versus 3.71% for the predictor. Removing the rank restriction raised native full replay to 98.23%, but barely changed the predictor. The projection advantage in exact hits persisted at a separately prescribed half-dose; neither half-dose arm beat no edit on pooled circular error.

A geometric diagnostic that can read held states is evidence of what a particular representation can retain, not evidence that a predictor can recover those states. Report both access regimes and keep their conclusions separate. In this setting the results do not isolate the learner's evidence budget from its feature map or training objective.

## Follow-up: test whether more evidence improves the direction or only increases edit size

The [activation-budget study](https://github.com/EF-Code/mechanism-twins/blob/main/docs/activation-budget.md) increased the fit set from six to sixteen identities per operand while holding the features and per-example reconstruction objective fixed. Native exact shifts rose from 1.56% to 4.30%, but held displacement reconstruction and mean circular error both worsened. Prescribing a common edit size made the difference smaller; neither budget beat no edit.

When measuring evidence scaling, keep held interventions and the learning objective fixed. Report edit norms and held activation reconstruction beside behavioral scores so an increase in exact hits is not mistaken for a better direction.

## Follow-up: compare input geometry without adding evidence

The [input-feature study](https://github.com/EF-Code/mechanism-twins/blob/main/docs/input-features.md) compared equal-width maps at the same fit budget and reconstruction loss. Circular anchors reduced native mean error relative to the lower Fourier bank (5.692 versus 6.560) and their shuffled control (6.609). The ordering persisted at matched size, but the no-edit reference was 2.986.

Changing features can change native edit magnitude and effective regularization even if parameter count and nominal penalty are fixed. Include a geometry-destroying control, report native and normalized interventions, and distinguish a gain over another edit from a gain over abstention.

## Follow-up: cross modifications rather than adding their separate gains

The [objective and factorial study](https://github.com/EF-Code/mechanism-twins/blob/main/docs/objectives-factorial.md) first changed the training loss on fixed circular features, then crossed activation budget, feature map and objective on independent checkpoints. More data, circular anchors and a mixed objective gave 2.96% exact shifts versus 0.54% with the original settings, but mean circular error was slightly worse. Reverting the objective improved average error, although no learned variant beat leaving the model alone. Dose tuning abstained at every site for the full mixed combination.

Report the combined condition and one-factor reversions on the same held units. Gains in one metric or in isolated experiments do not establish that criteria improve together. Include the no-edit reference and coverage so an apparently safer policy cannot hide that it acts on no cases.
