---
type: Architecture
title: Component responsibilities
description: Implemented module responsibilities and inward dependency direction.
status: draft
tags: [architecture, boundaries, dependencies]
generated: { by: copilot-cli/1.0.109, at: 2026-12-09T04:59:22.545Z }
sources:
  - resource: ../../src/core/index.ts
    title: Core exports
  - resource: ../../src/core/pm-capacity.ts
    title: Calculation composition
  - resource: ../../src/reinforcement/resolution.ts
    title: Reinforcement preparation
  - resource: ../../src/adapters/interaction.ts
    title: Outer orchestration
  - resource: ../../index.ts
    title: Package entry point
---

# Component responsibilities

The engine follows the [architecture philosophy](philosophy.md): integration
code may depend on calculation code, but calculation code must not depend on
file formats, presentation, or integrations.

## Dependency map

Read each arrow as **depends on**, not as runtime data flow.

```text
package entry point -> adapters -> reinforcement -> core
package entry point -----------------------------> core
package entry point ------------> reinforcement
adapters ----------------------------------------> core
core calculation -> core validation and contracts
```

Tests depend on the modules they exercise. The verification stub is not an
implemented verification layer.

## Ownership

| Location | Responsibility |
| --- | --- |
| `src/core/interfaces.ts` | Section, material, assumption, resolved-steel, and capacity contracts. |
| `src/core/types.ts` | Component names and component collection shape. |
| `src/core/helpers.ts` | Validate single-point engineering inputs. |
| `src/core/pm-capacity.ts` | Pure strain, stress, concrete-block, force, and moment functions composed into `capacityPoint`. |
| `src/core/index.ts` | Core export boundary. |
| `src/reinforcement/resolution.ts` | Aggregate caller-designated physical layers, validate optional depth bounds, and create explicit assumptions from named defaults. |
| `src/adapters/interaction.ts` | Resolve layers before a point calculation or evaluate an ordered list of neutral-axis depths. |
| `index.ts` | Intended package-facing exports; currently contains stale names. |
| `src/adapters/conversion.ts` | Empty placeholder; no conversion service exists. |
| `src/agent/verification.ts` | Placeholder verifier that always returns `false`; not evidence of numerical validity. |

## Extending without moving the mathematics

Keep the single-point core independent of physical bar layouts and neutral-axis
selection. Put layout interpretation in
[reinforcement preparation](../calculations/reinforcement.md), and iteration in
[adapters](../calculations/adapters.md). Unit conversion, JSON/CSV formats, UI,
reports, and Excel integrations belong outside the core.

Reuse existing pure functions when they own the needed responsibility. Do not
create a new abstraction merely for a hypothetical future caller, or consolidate
similar functions that change for different reasons without review.

The current source has export drift and engineering edge cases; this map
describes responsibility, not a clean-build guarantee. See
[development limitations](../development/workflow.md#known-implementation-limitations).
