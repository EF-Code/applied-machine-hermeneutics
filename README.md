# Applied Machine Hermeneutics

Applied Machine Hermeneutics is Emmanuel Francis’s proposed science of understanding artificial minds. It brings mechanistic interpretability, AI safety and cognitive engineering together around one objective: diagnose, explain and deliberately modify the computations that produce an AI system’s reasoning, with evidence that the explanation predicts behavior under intervention.

The program distinguishes three outcomes:

1. **Artifact validity.** Does the artifact meet its stated specification under the tested conditions?
2. **Explanatory fidelity.** Does the proposed explanation predict behavior that plausible alternatives do not?
3. **Human transfer.** Can a reader use the explanation to predict or justify behavior on a new case? This requires a separate evaluation with people.

The three are not interchangeable. A model can pass a behavioral check while several explanations remain consistent with it. A faithful account of a tested mechanism is not, by itself, evidence that a reader can apply it.

## Research artifacts

| Artifact | Scope | Status |
|---|---|---|
| [Research program](docs/research-program.md) | Define the field, its scope, and its evidential standards | Working charter |
| [ZetaReplay case protocol](docs/zetareplay-case-protocol.md) | Separate response-format changes from mathematical tactic selection | Proposed experiment |
| [Evidence protocol](docs/evidence-protocol.md) | Record competing explanations, discriminating probes, and unresolved alternatives | Working protocol |
| [Mechanism Twins](https://github.com/EF-Code/mechanism-twins) | Compare models that agree on ordinary inputs and respond differently to controlled changes | Controlled XOR pilot and [blinded Colab study](https://github.com/EF-Code/mechanism-twins/blob/main/docs/blinded-interventions.md) |

This repository houses the methodological work. Experiments live in their own repositories with their code, protocol, and results. The current experiments do not evaluate human transfer or show that the methods generalize to large models.
