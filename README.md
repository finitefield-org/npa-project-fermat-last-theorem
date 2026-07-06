# npa-project-fermat-last-theorem

Standalone NPA proof package for the Fermat Last Theorem proof closure.

This package was split out from the staging proof corpus in
`/Users/kazuyoshitoshiya/ff/npa/proofs`. The first split intentionally preserves
the original `Proofs.Ai.*` module names to avoid certificate churn.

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

From this repository root, using the sibling NPA checkout:

```sh
cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package check --root . --json
CARGO_BUILD_JOBS=1 cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package build-certs --root . --check --json
cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package verify-certs --root . --checker reference --json
cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package check-hashes --root . --json
cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package axiom-report --root . --check --json
cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package index --root . --check --json
cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package export-summary --root . --check --json
cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package publish-plan --root . --check --json
cargo run -q -p npa-cli --manifest-path ../npa/Cargo.toml -- package check-generated --root . --timings summary --json
```
