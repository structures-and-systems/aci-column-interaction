---
okf_version: "0.2"
---

# ACI column interaction knowledge bundle

This bundle describes the reinforced-concrete column axial-force/moment
engine, its engineering contracts, and its development boundaries. Start with
the project overview; use the calculation references for implementation detail.

## Project context

- [ACI Column Interaction Project](author-notes/project-overview.md) - Extract and calculate reinforced-concrete column P-M interaction points.
- [Author notes](author-notes/index.md) - Project purpose, priorities, and deliberate scope.
- [Engineering vocabulary](vocabulary.md) - Engineering terms, symbols, units, and sign conventions used by the engine.

## Architecture and calculations

- [Architecture](architecture/index.md) - Dependency direction, component ownership, and guiding principles.
- [Calculations](calculations/index.md) - Single-point equations, reinforcement preparation, and interaction orchestration.

## Development

- [Development](development/index.md) - Local commands, validation evidence, and known implementation limitations.

## Format and trust

These documents follow [OKF v0.2](https://github.com/GoogleCloudPlatform/open-knowledge-format/blob/main/SPEC.md),
the specification in the supplied reference. That repository is deprecated;
ongoing development has moved to
[open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format).
This bundle does not claim v0.3 conformance.

Each concept has YAML metadata and source paths. Indexes list their immediate
contents; only this root index declares the format version. Links use ordinary
relative Markdown paths so they also work when browsing this repository on
GitHub. Source paths are relative to their document and refer to the surrounding
repository, so distribute the repository with the bundle to retain provenance.

Concepts remain `draft` for owner and engineering review. `generated` identifies
the documentation producer, not engineering approval; no human verification or
computation attestation is claimed. Consult the
[development guide](development/workflow.md#known-implementation-limitations)
before treating examples or passing spreadsheet comparisons as design assurance.