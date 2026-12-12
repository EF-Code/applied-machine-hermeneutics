# Case protocol: answer format or proof reasoning?

**Status:** proposed experiment. No model intervention has been run.

The [frozen ZetaReplay comparison](https://github.com/EF-Code/zeta-replay/tree/3e93fd73e0613cabf9c9ca732649c85afd24e12c/experiments/gridpaths-transfer)
found two near-variant gains but no transfer gains. The base failed the
proof-text filter in 33/36 attempts; the adapter failed it in 2/36. This
does not establish that the adapter changed mathematical reasoning. The
sample is small, and neither model solved a harder problem.

## Competing explanations

- **Format effect:** the adapter favors tactic-like completions over copying
  the prompt. Once both models must select among valid Lean tactic strings,
  its advantage in choosing a goal-appropriate tactic largely disappears.
- **Tactic-selection effect:** the adapter favors tactics that make valid
  progress for the specific goal. A difference remains even when copying
  and malformed answers are excluded by construction.
- **Mixed or unresolved:** both effects occur, or the measurement is not
  powerful enough to discriminate. A format result alone cannot rule out a
  smaller tactic-selection effect.

## Behavioral test before activation patching

1. Assemble new goal families with several shape-matched pairs. Hold out
   entire families from probe selection; do not use these goals for
   training. Use the same context, quantization and checkpoint revisions
   within a comparison.
2. On each goal, use Lean to precheck a small candidate slate: proof-closing
   tactics, applicable but non-closing tactics, and syntactically valid
   tactics that fail. Use the closing subset for the primary ranking
   outcome; report progress separately if using it at all.
3. Compare free completion under matched explicit instructions, and the
   same models ranking a forced slate. Use a randomized label-to-candidate
   assignment, counterbalance label positions and average over rotations.
   Measure the within-goal log-odds of a closing choice against the
   non-closing choices. Include a uniform slate baseline and a shuffled
   goal control. For free completion report well-formedness and Lean
   acceptance separately over all attempts. Do not compare only the
   well-formed subset as if it were randomly selected.
4. Evaluate paired differences by held-out family. Freeze effect thresholds
   and the split before confirmatory runs. If too few goals distinguish
   the explanations, report a floor or an unresolved result; do not infer
   a mechanism from the original transfer score.

## Mechanistic follow-up

First measure same-model identity, repeat-run and precision noise on a
frozen checkpoint. If the behavioral distinction survives, disable
specified groups of LoRA contributions while all other weights remain
unchanged. Select groups on development families, then test the declared
effect on reserved families. Compare the selected group with identity
hooks, size-matched random groups, and no-adapter and full-adapter anchors.
Use a reversible calculation; do not alter the released model.

A format-mechanism claim predicts that the intervention changes
copy-versus-tactic behavior while leaving forced-slate ranking within a
predeclared equivalence margin. A tactic-selection claim predicts a
selective change in the forced slate too. Neither finding licenses an
unqualified claim about mathematical reasoning. Replication across
statement shapes, robustness to prompt layout, and regressions on
unrelated Lean tasks are separate obligations.
