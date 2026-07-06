# npa-project-fermat-last-theorem

Standalone [NPA](https://github.com/finitefield-org/npa) proof package for the
[Fermat Last Theorem](Proofs/Ai/NumberTheory/FermatLastTheorem/PositiveIntegerPart52/source.npa#L236)
proof closure, maintained by [Finite Field K.K.](https://finitefield.org/en/).

This package was split out from the staging proof corpus. The first split
intentionally preserves the original `Proofs.Ai.*` module names to avoid
certificate churn.

## Package Contents

- package: `npa-project-fermat-last-theorem`
- version: `0.1.0`
- copied `Proofs.Ai.*` modules: 104
- Fermat Last Theorem project modules: 82
- external imports: `Std.Logic.Eq`, `Std.Nat.Basic`

The copied closure is listed in
[`docs/flt-closure-manifest.md`](docs/flt-closure-manifest.md). The `Std.*`
imports are hash-pinned package imports through `vendor/npa-std`. The local
`source.npa`, `meta.json`, and `replay.json` files are sidecars; proof
acceptance is by canonical certificates and source-free verification.

## Verification

From this repository root, using an `npa` CLI on `PATH`:

```sh
npa package check --root . --json
CARGO_BUILD_JOBS=1 npa package build-certs --root . --check --json
npa package verify-certs --root . --checker reference --json
npa package check-hashes --root . --json
npa package axiom-report --root . --check --json
npa package index --root . --check --json
npa package export-summary --root . --check --json
npa package publish-plan --root . --check --json
npa package check-generated --root . --timings summary --json
```
