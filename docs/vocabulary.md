---
type: Reference
title: Engineering vocabulary
description: Engineering terms, symbols, units, and sign conventions used by the engine.
status: draft
tags: [engineering, vocabulary, units]
generated: { by: copilot-cli/1.0.109, at: 2026-12-09T04:59:22.545Z }
sources:
  - resource: ../src/core/interfaces.ts
    title: Core input and result contracts
  - resource: ../src/core/pm-capacity.ts
    title: Implemented equations and signs
  - resource: ../src/reinforcement/resolution.ts
    title: Layer aggregation and named defaults
---

# Engineering vocabulary

## Terms and symbols

| Term | Meaning in this repository |
| --- | --- |
| ACI | American Concrete Institute; the caller must select assumptions appropriate to the applicable code edition. |
| P-M interaction point | One pair of axial force (`P`) and bending moment (`M`) evaluated at a supplied neutral-axis state. |
| Neutral axis, `c` | Depth where the linear strain distribution is zero, measured from the compression face. `neutralAxisDepth` must be positive and finite, but may exceed section depth. |
| Compression face | The declared section face at depth zero, where `ultimateConcreteStrain` is applied. |
| Section width, `b` | Rectangular width perpendicular to the bending direction. |
| Section depth, `h` | Total depth from compression face to opposite face. |
| Steel depth, `d` | `depthFromCompressionFace` of a layer or a resolved group. It is not measured from the section centroid. |
| Resolved steel | Aggregate steel area and its area-weighted centroid depth, prepared outside the core. |
| Tension/compression group | Caller-designated reinforcement group names, not guaranteed stress states. Actual strain and stress depend on `c`. |
| Steel strain, `epsilon_s` | Dimensionless deformation from the linear section strain distribution. |
| Steel stress, `f_s` | Elastic modulus times strain, limited to positive and negative yield stress. |
| `beta1` | Caller-supplied multiplier converting neutral-axis depth to equivalent concrete block depth. |
| Concrete block depth, `a` | `min(beta1 * c, h)` in the current implementation. |
| Nominal capacity | Section resistance before a complete design-strength policy. Current `nominalAxialStrength` can already include an optional axial multiplier. |
| Factored capacity | Capacity after an applicable design strength-reduction policy; not a general implemented output mode. |
| Balanced condition | State where extreme tension steel reaches yield as the compression face reaches the assumed ultimate concrete strain; no dedicated solver is implemented. |
| Component breakdown | Concrete and steel forces, locations, and centroid moments; steel components also record strain and stress. |

## Units

No runtime unit conversion or unit-tag validation is performed. All inputs must
use a compatible unit system: length `L`, area `L^2`, stress and modulus `F/L^2`,
force `F`, and moment `F*L`. Strain, `beta1`, and stress/axial coefficients are
dimensionless.

For example, mm, mm2, and MPa (N/mm2) produce N and N-mm. Divide N by 1,000 for
kN and N-mm by 1,000,000 for kN-m. These conversions belong to a caller or
adapter, not the single-point core.

## Signs and datum

Compression force, strain, and stress are positive; tension values are negative.
All depths start at the compression face. Each component moment is
`force * (h / 2 - d)`, about the section centroid. Positive moment compresses the
declared compression face. A negative steel force below the centroid can
therefore produce a positive moment.

See [single-point equations](calculations/capacity-point.md),
[reinforcement resolution](calculations/reinforcement.md), and
[implementation limitations](development/workflow.md#known-implementation-limitations)
before interpreting result labels as engineering classifications.