---
type: Architecture
title: Architecture Philosophy
description: Core principles and guiding rules for the architecture of the codebase.
status: draft
tags: [architecture, rules, philosophy]
generated: { by: copilot-cli/1.0.109, at: 2026-12-09T04:59:22.545Z }
sources:
  - resource: ../../.github/copilot-instructions.md
    title: Repository Copilot instructions
---

# Architecture Philosophy

*Author's Note:* The author cares about the hygiene of the code and aims to keep it clean and maintainable. Consider the perspective of a human reader, which means intent and semantics are critical for making the code easy to read.

The core defines what a calculation contains, how its steps run and what gets
recorded as a result. Other parts of the framework read calculation files or
turn results into reports. Changing a file format or a report layout should
not change the maths.

We use the dependency rule from Clean Architecture: code in an outer layer
can rely on code further in, but not the other way round.

Read each arrow as **depends on**, not **sends data to**. A result flows out
to a report, but only the reporting code needs to know how to display it.
The calculation can run without a report.

See [component responsibilities](overview.md) for the current dependency map
and [project purpose](../author-notes/project-overview.md) for scope. The
principles below are architectural requirements, not a claim that every current
module is complete or conforms without qualification.

## Core Principles

### 1. Reusable Components

- Look for an existing component first. Reuse it if the new work belongs there. If reuse would give it an unrelated job or make an inner layer depend on an outer one, keep the work separate.
- Same for helper and utility functions: check if an existing function can be reused before writing a new one.
- Flag duplicates and overlaps for review. Similarity alone is not a reason to merge code that changes for different reasons.
- Push back persistently against redundancy and unnecessary proliferation of components. Sometimes DRY is also about similar functionality being implemented in multiple places.
- Encourage refactoring and consolidation BUT always flag for review.

### 2. Clear Separation of Concerns, Responsibility, and Boundaries

- Each component should have a well-defined responsibility and should not take on tasks outside its scope.
- Avoid mixing different layers of the architecture; for example, core calculation logic must never handle presentation concerns.
- Define clear boundaries between components while avoiding unnecessary abstractions.
- Ensure that changes in one component have minimal impact on others, promoting maintainability and reducing coupling.
- Regularly review the architecture to identify and correct any violations of these principles.

### 3. Readability

- Code structure tells a story if you look closely.
- Reading a few lines should allow us to understand the purpose and intent of the code without having to look around just to derive some context.
- Make intent clear through meaningful names, comments, and structure.
- Prefer clear and simple. 

### 4. Resist "Entropy"

- It is ALWAYS easy to add functionality and pile up code on top of another BUT this is NOT the right approach for long-term maintainability.
- Be careful when making additions or extensions as it is easy to introduce complexity, hidden coupling and duplications (among other issues) and can go downhill from there.
- Regularly review the codebase.
- Flag potential sources of technical debt and suggest appropriate refactoring actions. Ask for explicit permission to proceed.
- Avoid quick and "dirty" fixes that can compromise long-term code quality.

## Architecture Conformance Gate

Before implementing a change:

- Identify the existing component that owns the responsibility and the
  existing mechanism that can support it.
- If proposing a new component, type, helper or responsibility boundary, state
  the concrete limitation that prevents reusing the existing one. Semantic
  specificity or hypothetical future needs alone are not sufficient reasons.
- Check that dependencies follow the architecture direction and that the
  change does not give a component work outside its responsibility.
- If ownership is unclear or a principle appears to conflict with the
  requirement, STOP for review and WAIT for EXPLICIT guidance before coding rather than silently choosing
  an exception. ASK for EXPLICIT permission before proceeding.
