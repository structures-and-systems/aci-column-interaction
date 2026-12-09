---
type: Reference
title: Interaction adapters
description: Layer-based point preparation and ordered neutral-axis iteration outside the core.
status: draft
tags: [adapters, interaction, orchestration]
generated: { by: copilot-cli/1.0.109, at: 2026-12-09T04:59:22.545Z }
sources:
  - resource: ../../src/adapters/interaction.ts
    title: Adapter implementation
  - resource: ../../test/adapters/interaction.test.ts
    title: Intended adapter behavior tests
  - resource: ../../src/adapters/conversion.ts
    title: Empty conversion placeholder
---

# Interaction adapters

Adapters compose [reinforcement resolution](reinforcement.md) and
[single-point capacity](capacity-point.md). They keep physical layers and
neutral-axis iteration out of the core, following the
[dependency rule](../architecture/overview.md).

## Layer-based point calculation

`capacityPointFromLayers(input: LayerBasedPmCapacityInput): CapacityPoint`
accepts core section, material, assumption, and neutral-axis data plus
`reinforcement: { tensionLayers, compressionLayers? }`.

It derives reinforcement depth bounds from `input.section.depth`, resolves the
groups, then calls `capacityPoint`. The caller cannot specify a competing
`sectionDepth` through the adapter's typed reinforcement contract. The adapter
does not change material values or assumptions.

`capacityPointFromLayers` is the actual source name. The package entry point,
README, and adapter tests still use `calculatePmCapacityPointFromLayers`.
Those names are not currently interchangeable.

## Interaction diagram

`calculateInteractionDiagram(baseInput, neutralAxisDepths)` takes:

- `PmCapacityBaseInput`: `CapacityInput` without `neutralAxisDepth`, with steel
  already resolved.
- A nonempty readonly collection of positive finite neutral-axis depths, in
  the same length unit as the section.

It validates the depth collection before calculating points. Invalid values
throw indexed `RangeError` messages, such as
`neutralAxisDepths[1] must be a positive finite number.` An empty collection
throws `At least one neutral-axis depth is required.`

The implementation maps each depth to one core call and returns a readonly
array of capacity points. It preserves order and repeated depths and does not
mutate the supplied collection or base input.

Conceptually, this is an ordinary array `map`, like a Python list comprehension:
one supplied neutral-axis depth produces one result, without changing selection
policy. It does not choose sampling density, sort, deduplicate, add endpoints,
solve a balanced condition, interpolate an envelope, or classify capacity.
Any point calculation error propagates; no partial-success result is returned.

## Current boundaries and blockers

All units, signs, output multiplier behavior, and engineering limitations are
inherited from the core. Missing compression steel currently fails during core
moment assembly. The reinforcement module's stale type import and adapter tests'
stale function imports also prevent a clean repository validation run.

`src/adapters/conversion.ts` is empty. No implemented adapter converts units or
reads/writes JSON, CSV, or Excel. Keep future formats outside the core rather
than adding integration concerns to the calculation.

See [development limitations](../development/workflow.md#known-implementation-limitations)
before using the package-level examples in the README.
