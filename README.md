# mncs-physics

<!-- MNCS:generated:begin -->
## Project entry

Scientifically accurate machine-native physics substrate for MNCS: quantities, mechanics, integration, and conservation with explicit numerical contracts, where correctness outranks convenience.

```bash
../mncs-language/target/release/mncs test tests/native/constant_tests.mncs --library src --library ../mncs-numerics/src --library ../mncs-geometry/src --library ../mncs-test/native --library ../mncs-stdlib/library --result target/constant.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/native/dim_tests.mncs --library src --library ../mncs-numerics/src --library ../mncs-geometry/src --library ../mncs-test/native --library ../mncs-stdlib/library --result target/dim.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/native/mech_tests.mncs --library src --library ../mncs-numerics/src --library ../mncs-geometry/src --library ../mncs-test/native --library ../mncs-stdlib/library --result target/mech.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/native/model1d_tests.mncs --library src --library ../mncs-numerics/src --library ../mncs-geometry/src --library ../mncs-test/native --library ../mncs-stdlib/library --result target/model1d.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/native/quantity_tests.mncs --library src --library ../mncs-numerics/src --library ../mncs-geometry/src --library ../mncs-test/native --library ../mncs-stdlib/library --result target/quantity.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/native/unit_tests.mncs --library src --library ../mncs-numerics/src --library ../mncs-geometry/src --library ../mncs-test/native --library ../mncs-stdlib/library --result target/unit.json --format json
```

```bash
../mncs-language/target/release/mncs test tests/native/vecmech_tests.mncs --library src --library ../mncs-numerics/src --library ../mncs-geometry/src --library ../mncs-test/native --library ../mncs-stdlib/library --result target/vecmech.json --format json
```

Declared capabilities (declarations do not establish execution health):

- `physics-core/0.1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

Scientifically accurate machine-native physics for MNCS.

`mncs-physics` is a reusable scientific physics substrate for systems such as `mncs-engine`, robotics, simulation, digital twins, and scientific workloads. It is also a deliberate low-level correctness and numerical-precision pressure project for `mncs-language`.

## Initial scope

- physical quantities, dimensions, units, and constants
- classical mechanics and rigid-body foundations
- numerical integration and dynamical systems
- thermodynamic, electromagnetic, optical, and orbital foundations
- conservation-law and reference-case verification
- CPU/GPU execution with explicit numerical contracts
- reproducibility, tolerances, uncertainty, and evidence

## Design direction

Scientific correctness outranks convenience. Fast/approximate execution may exist, but it must be explicit and must not silently weaken strict, reproducible, or validated modes.

## Status

First canonical implementation operational (Profile 0.18):
SI dimensions, units, quantities, pinned constants, checked scalar
and vector mechanics, and a constant-force 1D slice — 51 native
tests plus a 45-check independent oracle, all passing. Details in
`docs/VERIFICATION.md`; ownership boundary in
`docs/PHYSICS_MODEL.md`.

## Repository layout

- `src/physics/` — native library (`dim`, `unit`, `quantity`,
  `constant`, `mech`, `vecmech`, `model1d`)
- `tests/native/` — seven `mncs-test` contract suites
- `docs/PHYSICS_MODEL.md` — what Physics owns (and does not)
- `docs/VERIFICATION.md` — what the foundation proves
- `docs/ARCHITECTURE.md` — layers and staged build plan
- `docs/rfcs/0001-foundation.md` — foundational scientific-computing contract
- `docs/LANGUAGE_PRESSURES.md` — MNCS language/compiler/runtime pressure ledger
- `AGENTS.md` — contributor and agent operating contract

## Verification

Run each command in the project entry above from the repository root. Each suite writes its own JSON result under `target/`. Independent checks in `mncs-reference-studies/experimental/native-oracles/mncs-physics/` run separately.
