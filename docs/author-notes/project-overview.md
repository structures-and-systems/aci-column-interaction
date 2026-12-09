---
type: Reference
title: ACI Column Interaction Project
description: Extract and calculate reinforced-concrete column P-M interaction points.
tags: [reference, guide]
status: draft
generated: { by: copilot-cli/1.0.109, at: 2026-12-09T04:59:22.545Z }
sources:
  - resource: ../../.github/copilot-instructions.md
    title: Repository purpose and engineering contracts
  - resource: ../../src/core/pm-capacity.ts
    title: Single-point implementation
  - resource: ../../src/adapters/interaction.ts
    title: Layer and interaction adapters
---

# ACI Column Interaction Project

## Project Purpose

This project extracts the engineering capability behind an Excel/VBA reinforced-concrete column-design tool. Given section data, material properties, reinforcement information, and a neutral-axis position, the core calculates one axial-force/moment (P-M) capacity point for a rectangular section. An outer adapter evaluates caller-supplied neutral-axis positions to form an interaction diagram.

The original automation made it practical to explore more reinforcement alternatives. Preserve that outcome: the project supports better engineering decisions by making the design space inexpensive to evaluate, not merely by reproducing a spreadsheet.

The implementation is still under development. Package exports and some tests
use older names, and several engineering behaviors need review. See the
[development guide](../development/workflow.md#known-implementation-limitations);
this documentation is not certification of ACI compliance.

## Current Codebase Architecture

- Keep the engineering engine independent of Excel, a UI, a terminal, file formats, and other integrations.
- Use explicit, structured input and output contracts. JSON, CSV, or another client format belongs outside the core.
- Prefer small, stateless, pure TypeScript functions with clear names. This is calculation-heavy input/process/output logic, not an object lifecycle.
- Keep ACI-derived assumptions and factors explicit in inputs or named constants; do not conceal engineering assumptions in unexplained literals.
- Design calculation helpers so they can be unit-tested independently, then compose them into the single-neutral-axis P-M calculation.

## Current series scope

The core capability is a single P-M interaction point. Its calculation sequence is:

1. Receive inputs for one neutral-axis state.
2. Establish the section strain distribution.
3. Determine reinforcement strain.
4. Convert steel strain to stress and cap it at yield.
5. Calculate the concrete compression block.
6. Calculate component forces and their locations.
7. Resolve net axial force and moment.
8. Assemble the capacity point.

The current function is `capacityPoint`, returning `nominalAxialStrength`,
`nominalMoment`, the supplied neutral-axis depth, and component breakdowns.
See [single-point capacity](../calculations/capacity-point.md) for equations,
units, an executable source-module example, and the axial multiplier caveat.

## Deliberate boundaries

- A neutral-axis loop that produces a full interaction diagram is orchestration outside the single-point core function.
- Reinforcement-layout interpretation, including turning multiple bar layers into effective depths and aggregate areas, is a separate responsibility from the core calculation.
- The balanced condition is a separate final calculation, not a prerequisite for the initial capacity-point implementation.
- Balanced, tension-controlled, and compression-controlled classifications remain outside the implemented output contract.
- A consistent nominal/factored design-output policy remains separate work. The current optional `axialStrengthCapFactor` multiplies axial output only; it is not a complete strength-reduction or maximum-axial-capacity calculation.
- Do not couple new engineering logic to the old Excel/VBA implementation.

## Development conventions

- Use TypeScript with the repository's strict compiler settings and ESM conventions.
- Keep units consistent across each calculation contract; document a chosen unit system when introducing a public contract.
- Make sign conventions for force, moment, strain, and datum explicit at contract boundaries.
- Do not use `any` in new calculation code. Model engineering data and result states with precise types.

See [architecture philosophy](../architecture/philosophy.md) and
[component responsibilities](../architecture/overview.md) before extending the
engine. [Reinforcement resolution](../calculations/reinforcement.md) owns layer
aggregation; [adapters](../calculations/adapters.md) own iteration.

## Testing

- Use Jest for unit testing. Expected, edge, and error cases are the testing goal,
  not a statement of complete current coverage.
- The [development guide](../development/workflow.md) lists the actual `test/`
  locations, commands, spreadsheet comparison scope, and current blockers.
