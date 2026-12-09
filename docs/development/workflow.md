---
type: Playbook
title: Development workflow and validation
description: Local commands, test responsibilities, and current implementation limitations.
status: draft
tags: [development, testing, limitations]
generated: { by: copilot-cli/1.0.109, at: 2026-12-09T04:59:22.545Z }
sources:
  - resource: ../../package.json
    title: Local scripts and dependencies
  - resource: ../../tsconfig.json
    title: Strict TypeScript settings
  - resource: ../../jest.config.mjs
    title: Jest configuration
  - resource: ../../test/core/pm-validation.test.ts
    title: Spreadsheet comparison methodology
  - resource: ../../test/core/pm-points.ts
    title: Comparison points and excluded tail
  - resource: ../../src/core/pm-capacity.ts
    title: Current numerical limitations
  - resource: ../../index.ts
    title: Stale package exports
  - resource: ../../src/reinforcement/resolution.ts
    title: Stale assumption type import
  - resource: ../../src/agent/verification.ts
    title: Verification stub
---

# Development workflow and validation

The repository is a private TypeScript ESM package using Bun and Jest.
`package.json` points its module entry to root `index.ts`. No release build,
linter, or CI workflow is configured.

## Local commands

Run these from the repository root with Bun installed. Use `bun install` when
dependencies are missing.

```sh
bun run typecheck
bun run test
bun run checkTest
bun run test-pm
bun run test-core
bun run test:watch
bun run test -- test/core/pm-capacity.test.ts -t "caps both compression and tension stress at yield"
```

`typecheck` uses `tsc --noEmit`. `checkTest` runs type-checking before tests and
stops if type-checking fails. `test-pm` selects the point-calculation suite;
`test-core` selects the core test directory. The watch command is interactive.

The tests are in `test/`, not `src/`; the single-test example currently in the
README and Copilot instructions uses an outdated path.

TypeScript enables `strict`, `noUncheckedIndexedAccess`, and
`noImplicitOverride`. Prefer precise data types, readonly contracts, and pure
functions. New calculation code must not use `any`.

## Test responsibilities

| File | Current purpose |
| --- | --- |
| `test/core/pm-capacity.test.ts` | Steel strain/stress/yield limits, a concrete block fixture, compression steel, and axial output. Several older point tests are commented out. |
| `test/core/fixtures.ts` | Shared section input, spreadsheet-derived expected values, and relative-tolerance helper. |
| `test/core/pm-validation.test.ts` | Compare sampled outputs to spreadsheet-derived `pmTestPoints`. |
| `test/core/pm-points.ts` | Two stored point arrays; the comparison suite uses `pmTestPoints`, whose low-neutral-axis tail is commented out. |
| `test/reinforcement/resolution.test.ts` | Intended aggregation, bounds, optional groups, and assumption-default checks; blocked by the stale type import. |
| `test/adapters/interaction.test.ts` | Intended layer delegation, ordered iteration, nonmutation, and invalid-depth checks; blocked by stale function imports. |

The spreadsheet comparison applies `0.65 * nominalAxialStrength / 1000` and
`0.90 * nominalMoment / 1000000`, then checks relative error below `0.015`
(1.5%). The input already applies `axialStrengthCapFactor: 0.8`.
Those test-local choices are not a general implemented design-strength policy.
The tolerance helper divides by the expected value, so it is not suitable for
zero-valued expected results.

Passing sampled comparisons does not establish code-edition compliance,
arbitrary-section accuracy, or validity of excluded states. The stored fixtures
are evidence of selected spreadsheet agreement, not an independently attested
engineering reference.

## Observed baseline

On 2026-12-09, before documentation edits:

| Command | Result |
| --- | --- |
| `bun run typecheck` | Failed with nine stale-export/type-import diagnostics. |
| `bun run test -- --runInBand` | Two suites passed and two failed to compile; 64 executed tests passed. |

The core example in [single-point capacity](../calculations/capacity-point.md)
was executed directly with Bun and matched the documented values to floating
point precision. An omitted-compression call reproduced the `TypeError`
described below. These observations do not make the full repository healthy.

## Known implementation limitations

These issues existed before this documentation work. They are recorded here
without changing calculation code or expanding scope into a repair.

| Area | Current limitation |
| --- | --- |
| Package exports | Root `index.ts` exports older `calculate*` function names absent from `src/core/index.ts`; the core now exports `capacityPoint`, `concreteCompressionBlock`, `steelStrain`, `steelStress`, and `steelStressWithYieldCap`. |
| Adapter name | Source defines `capacityPointFromLayers`; root exports and adapter tests still request `calculatePmCapacityPointFromLayers`. |
| Assumption type | Reinforcement imports nonexistent `PmCalculationAssumptions`; the current core contract is `CalculationAssumptions`. |
| Optional compression steel | Core input accepts absence/`null`, but moment assembly dereferences the missing component. Such calls throw `TypeError` rather than return a valid tension-only result. |
| Axial multiplier | `axialStrengthCapFactor` is not validated and multiplies all axial results, including tension; it neither limits maximum capacity nor scales component forces or moment. |
| Concrete displacement | The entire compression-designated steel area is subtracted regardless of its location relative to the block, with the corrected force still acting at the gross block centroid. Tension-designated steel overlap is not subtracted. Review before extrapolating beyond tested states. |
| Group aggregation | One centroid per group is not generally equivalent to per-layer yield-capped stress calculation; no approximation error is estimated. |
| Verification | `verifyRectangularPM` uses `any` inputs and always returns `false`; it is not a numerical validator or an OKF attester. |
| Conversion | `src/adapters/conversion.ts` is empty; callers own unit consistency and conversions. |
| Design features | No balanced-point solver, control-state classification, or complete nominal/factored output policy is implemented. |

## Changing code and maintaining this bundle

Before implementation, identify the owning module and check the
[architecture conformance gate](../architecture/philosophy.md#architecture-conformance-gate).
Reuse helpers without giving inner layers integration responsibilities. Keep
ACI assumptions explicit and preserve documented units, signs, and datum.

Add focused tests for changed behavior, run the smallest relevant suite, then
type-check. Existing baseline failures must be distinguished from new failures;
do not report a full green result while the stale imports remain.

When a contract or equation changes, update its concept and source references,
then its directory index if the summary changes. Use `generated` for production
metadata and reserve `verified` for an actual independent confirmation.
Do not mark engineering knowledge human-reviewed just because an agent parsed
its YAML or executed an example.
