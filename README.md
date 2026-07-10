# npa-project-fermat-last-theorem

Standalone [NPA](https://github.com/finitefield-org/npa-core) proof package for the
[Fermat Last Theorem](proofs/Proofs/Ai/NumberTheory/FermatLastTheorem/PositiveIntegerSolutionFalseStdNatKernelEqAtLeastThreeFromOrderedFieldNoCounterexampleDataBridgeFree/source.npa#L246)
proof closure, maintained by [Finite Field K.K.](https://finitefield.org/en/).

This package was split out from the staging proof corpus. It keeps the
`Proofs.Ai.*` namespace used by the corpus, while the Fermat Last Theorem
submodules use semantic names rather than generation-order batch names.

## Package Contents

- package: `npa-project-fermat-last-theorem`
- version: `0.1.0`
- copied `Proofs.Ai.*` modules: 115
- Fermat Last Theorem project modules: 93
- external imports: `Std.Logic.Eq`, `Std.Nat.Basic`

The copied closure is listed in
[`docs/flt-closure-manifest.md`](docs/flt-closure-manifest.md). The `Std.*`
imports are hash-pinned package imports through `proofs/vendor/npa-std`. The local
`source.npa`, `meta.json`, and `replay.json` files are sidecars; proof
acceptance is by canonical certificates and source-free verification.

## Verification

From this repository root, using an `npa` CLI on `PATH`:

Fresh checkouts do not track `proofs/generated/*.json`. Run the write-mode
metadata commands before `check-hashes`, generated artifact `--check` commands,
or `check-generated`. These commands write artifact files directly; do not
redirect command-result JSON into `proofs/generated`.

```sh
npa package check --root proofs --json
CARGO_BUILD_JOBS=1 npa package build-certs --root proofs --json
npa package axiom-report --root proofs --json
npa package index --root proofs --json
npa package export-summary --root proofs --json
npa package publish-plan --root proofs --json
npa package verify-certs --root proofs --checker reference --json
npa package check-hashes --root proofs --json
npa package axiom-report --root proofs --check --json
npa package index --root proofs --check --json
npa package export-summary --root proofs --check --json
npa package publish-plan --root proofs --check --json
npa package check-generated --root proofs --timings summary --json
```
