---
type: Reference
title: Reinforcement resolution
description: Area-weighted layer aggregation, validation, and explicit assumption defaults.
status: draft
tags: [engineering, reinforcement, assumptions]
generated: { by: copilot-cli/1.0.109, at: 2026-12-09T04:59:22.545Z }
sources:
  - resource: ../../src/reinforcement/resolution.ts
    title: Reinforcement utilities
  - resource: ../../test/reinforcement/resolution.test.ts
    title: Intended utility behavior tests
---

# Reinforcement resolution

The core accepts steel area and centroid depth, not individual bars.
`src/reinforcement/resolution.ts` prepares that contract from caller-designated
layers without using the neutral-axis state.

## Schema and functions

A `ReinforcementLayer` contains `area` and `depthFromCompressionFace`.
`ReinforcementGroups` contains required `tensionLayers`, optional
`compressionLayers`, and optional `sectionDepth`. Areas and depths must use
the same units as the [core](capacity-point.md).

| Function | Responsibility |
| --- | --- |
| `calculateAreaWeightedDepth(layers)` | Return total area and area-weighted centroid for a nonempty group. |
| `resolveSteelGroup(layers, sectionDepth?)` | Validate optional section bounds, then aggregate one group. |
| `resolveReinforcement(groups)` | Resolve required tension and optional compression groups independently. |
| `createPmCalculationAssumptions(beta1, overrides?)` | Combine named defaults and overrides with explicit caller-supplied `beta1`. |

For layers `i`, the aggregation is:

```text
area  = sum(area_i)
depth = sum(area_i * depth_i) / area
```

For areas 400 and 800 mm2 at depths 400 and 450 mm, the result is 1,200 mm2 at
433.3333333333333 mm. This is a weighted average, not the mean of layer depths.

Every layer area must be positive and finite, and every depth nonnegative and
finite. If supplied, `sectionDepth` must be positive and finite; layer depths
cannot exceed it. Invalid values and empty required groups throw `RangeError`.
An omitted or empty compression group produces no `compressionSteel` field.

## Engineering boundary

The caller chooses which layers belong to each group. The resolver neither
checks bar fit/spacing nor reclassifies groups as the neutral axis moves.
Actual steel stress signs are calculated by the core.

Aggregation evaluates each group at one centroid. It is not generally
equivalent to independently calculating every physical layer when some layers
yield and others remain elastic. Select groupings with that model limitation
in mind; the utilities do not quantify the resulting approximation.

## Assumption defaults

`DEFAULT_ACI_PMA_ASSUMPTIONS` is frozen and contains:

| Assumption | Default |
| --- | --- |
| `ultimateConcreteStrain` | `0.003` |
| `rectangularCompressionStressCoefficient` | `0.85` |

`beta1` has no default because the applicable value depends on concrete strength
and code edition. Overrides replace named defaults; the final `beta1` comes
from the required argument. The factory itself does not validate values.

## Current availability

The file still imports the removed type name `PmCalculationAssumptions`
instead of the current `CalculationAssumptions`. This blocks its Jest suite and
repository type-checking. The functions above describe the source's implemented
logic, not a working typed package release. See the
[development guide](../development/workflow.md#known-implementation-limitations).

Also, the resolver's valid absent-compression output currently encounters the
core's missing-compression moment bug when used for a capacity calculation.
Resolution and calculation have separate responsibilities and failure modes.
