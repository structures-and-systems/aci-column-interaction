---
type: Reference
title: Single-point capacity
description: Inputs, equations, signed outputs, and a source-module example for one neutral-axis state.
status: draft
tags: [engineering, calculation, capacity]
generated: { by: copilot-cli/1.0.109, at: 2026-12-09T04:59:22.545Z }
sources:
  - resource: ../../src/core/pm-capacity.ts
    title: Capacity equations
  - resource: ../../src/core/interfaces.ts
    title: Input and result schema
  - resource: ../../src/core/helpers.ts
    title: Input validation
  - resource: ../../test/core/fixtures.ts
    title: Example section and materials
---

# Single-point capacity

`capacityPoint(input: CapacityInput): CapacityPoint` calculates one rectangular
section state. It does not find a neutral-axis position for an applied load.
The caller supplies that position and
[resolved reinforcement](reinforcement.md).

## Schema

| Input | Fields and meaning |
| --- | --- |
| `section` | Positive finite `width` and `depth`, in length units. |
| `neutralAxisDepth` | Positive finite depth `c` from the compression face; may exceed section depth. |
| `concrete` | Positive finite `compressiveStrength`, in stress units. |
| `steel` | Positive finite `yieldStrength` and `elasticModulus`, in stress units. |
| `assumptions` | Positive finite `ultimateConcreteStrain`, `beta1`, and `rectangularCompressionStressCoefficient`; optional `axialStrengthCapFactor`. |
| `tensionSteel` | Required positive finite `area` and centroid `depthFromCompressionFace` within `[0, section.depth]`. |
| `compressionSteel` | Optional or `null` in the contract, with the same area/depth rules when supplied. **Current calculation fails if absent; see limitations below.** |

Validation throws `RangeError` for the stated numerical constraints. It does
not validate the optional axial multiplier, enforce code-specific coefficient
ranges, or check unit compatibility. Low-level equation helpers do not call the
full input validator.

Use compatible units throughout. MPa and mm produce N and N-mm. Compression
force, stress, and strain are positive; tension is negative. Depth zero is the
compression face, and moments are about the section centroid. See
[vocabulary](../vocabulary.md) for signs and conversions.

## Calculation

With steel centroid depth `d`, section depth `h`, width `b`, concrete strength
`fc`, steel modulus `Es`, and yield strength `fy`, the source performs:

```text
epsilon_s = ultimateConcreteStrain * (1 - d / c)
f_s       = max(-fy, min(fy, Es * epsilon_s))
F_s       = area * f_s

a         = min(beta1 * c, h)
C_gross   = rectangularCompressionStressCoefficient * fc * b * a
d_concrete = a / 2

M_i       = F_i * (h / 2 - d_i)
P_sum     = C_net + F_tensionSteel + F_compressionSteel
M_sum     = M_concrete + M_tensionSteel + M_compressionSteel
```

When a compression group is supplied, the current implementation always uses:

```text
C_net = C_gross
      - compressionSteel.area * fc * rectangularCompressionStressCoefficient
```

It retains `a / 2` as the concrete force location after this subtraction. The
subtraction is not conditional on the steel being within the block, and it does
not account for overlap by the tension-designated group. This is a description
of the source, not an endorsement of those edge-case engineering assumptions.

The result contains:

| Field | Current meaning |
| --- | --- |
| `neutralAxisDepth` | Supplied `c`, unchanged. |
| `nominalAxialStrength` | `P_sum * (axialStrengthCapFactor ?? 1)`. |
| `nominalMoment` | `M_sum`, with no axial multiplier or design strength-reduction factor. |
| `components` | Concrete and steel forces, compression-face locations, and centroid moments. Steel components also include signed strain and stress. |

Component forces sum to `P_sum`, not necessarily `nominalAxialStrength` when
the optional multiplier differs from one. Despite its name,
`axialStrengthCapFactor` scales every axial result; it does not implement a
maximum-capacity limit. No balanced-state or strength-control classification
is returned.

## Example

The package entry point currently has stale exports. This example uses the
actual core module; save it at the repository root and run it with Bun.

```ts
import { capacityPoint } from "./src/core/index.ts";

const point = capacityPoint({
  section: { width: 450, depth: 450 }, // mm
  neutralAxisDepth: 300, // mm
  concrete: { compressiveStrength: 21 }, // MPa
  steel: { yieldStrength: 414, elasticModulus: 200_000 }, // MPa
  assumptions: {
    ultimateConcreteStrain: 0.003,
    beta1: 0.85,
    rectangularCompressionStressCoefficient: 0.85,
    axialStrengthCapFactor: 0.8,
  },
  tensionSteel: { area: 402, depthFromCompressionFace: 392 }, // mm2, mm
  compressionSteel: { area: 402, depthFromCompressionFace: 62.5 },
});

console.log(point.nominalAxialStrength); // approximately 1,706,857.44 N
console.log(point.nominalMoment); // approximately 238,405,606.5 N-mm
```

This reproduces a current fixture input and current source behavior. These
coefficients are example assumptions, not an automatic selection for every
concrete strength or code edition.

## Limitations

Although the input contract permits missing compression steel, moment assembly
currently dereferences that missing component and throws `TypeError`.
Do not use zero-area dummy steel as a workaround; validation requires positive
area.

Before relying on these results, review the
[development limitations](../development/workflow.md#known-implementation-limitations),
particularly concrete displacement, output multipliers, and limited
spreadsheet comparison scope.
