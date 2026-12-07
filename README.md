# Applied Machine Hermeneutics

Applied Machine Hermeneutics is Emmanuel Francis’s research program on turning explanations of computational artifacts into claims that can be tested. The practical question is not only whether an artifact produces the right output, but whether an explanation predicts what will happen on a new input or under a specified intervention.

The program distinguishes three outcomes:

1. **Artifact validity.** Does the artifact meet its stated specification under the tested conditions?
2. **Explanatory fidelity.** Does the proposed explanation predict behavior that plausible alternatives do not?
3. **Human transfer.** Can a reader use the explanation to predict or justify behavior on a new case? This requires a separate evaluation with people.

The three are not interchangeable. A model can pass a behavioral check while several explanations remain consistent with it. A faithful account of a tested mechanism is not, by itself, evidence that a reader can apply it.

## Research artifacts

| Artifact | Scope | Status |
|---|---|---|
| [Evidence protocol](docs/evidence-protocol.md) | Record competing explanations, discriminating probes, and unresolved alternatives | Working protocol |
| [Mechanism Twins](https://github.com/EF-Code/mechanism-twins) | Compare models that agree on ordinary inputs and respond differently to controlled changes | Controlled XOR pilot and [blinded Colab study](https://github.com/EF-Code/mechanism-twins/blob/main/docs/blinded-interventions.md) |

This repository houses the methodological work. Experiments live in their own repositories with their code, protocol, and results. The current experiments do not evaluate human transfer or show that the methods generalize to large models.
