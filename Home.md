# Semantic Language Wiki

flowchart LR
    A[.semantic Source] --> B[Frontend]
    B --> C[Semantic Analysis]
    C --> D[IR Layer]
    D --> E[Optimization]
    E --> F[SemCode Emit]
    F --> G[Verifier]

    G -->|Reject| H[Error]
    G -->|Accept| I[VM Runtime]

    I --> J[Execution]
    I --> K[Host Boundary]

Semantic is a language and toolchain repository centered on deterministic executable semantics.

At repository level, the project brings together several layers in one place:

- the source language surface
- semantic analysis and module resolution
- IR lowering and verification
- SemCode bytecode emission
- VM execution and disassembly
- PROMETHEUS runtime, state, rules, audit, and capability crates
- roadmap, architecture, compatibility, and release-facing contract documents

This wiki is a compact entry point for readers who want orientation first and details second.

## What Semantic Is

Semantic is described in the repository as a Rust-like language and toolchain for reasoning rules, semantic state transitions, and explicit executable logic inside the broader PROMETHEUS system model.

In practical terms, the project is organized around a few stable ideas:

- source programs should compile through explicit phases
- admitted behavior should be documented as contract surface, not left implicit
- runtime execution should stay deterministic and verifier-aware
- widening should happen only through explicit scope decisions

The repository therefore acts both as implementation and as a contract record for what is currently admitted on the stable line and what is only present on `main`.

## Repository Structure

The current repository includes:

- frontend crates for parsing, typing, and source-level semantics
- IR crates for lowering, validation, and optimizer-stage work
- VM and SemCode support for execution and disassembly
- CLI entrypoints such as `smc` and `svm`
- PROMETHEUS crates for ABI, capabilities, runtime, state, rules, and audit
- documentation bundles for architecture, language spec, roadmap, and compatibility

This means the repository is not only a compiler implementation. It is also the place where bytecode contracts, execution boundaries, runtime behavior, and release expectations are kept aligned.

## Project Origin

Semantic is an original project by [skulmakov-oss](https://github.com/skulmakov-oss).

The language, toolchain, runtime boundaries, and roadmap documents are maintained as one connected repository program, so project authorship and project stewardship remain visible at repository level.

For a fuller note, see [Project Origin](Project-Origin).

## Formal Reading Aids

For readers who want a more structured or mathematical entry into the project,
the wiki also includes:

- [Formal Notes](Formal-Notes) for compact mathematical explanations of core carriers, contracts, and typed refinements
- [Execution Model](Execution-Model) for a staged description of the path from source text to verified execution
- [Glossary](Glossary) for short neutral definitions of project terms

These pages are explanatory companions. The repository spec remains authoritative.

- [Architecture](Architecture) for the repository’s staged technical structure
- [Roadmap](Roadmap) for milestone reading and current development position

## Execution Path

The repository’s execution story can be read as a staged pipeline:

1. source text is parsed and analyzed
2. the program is lowered into an intermediate representation
3. IR is validated and can pass through deterministic optimization stages
4. the program is emitted as SemCode bytecode
5. SemCode is validated and executed inside the VM

The important point is not only that these stages exist, but that the ownership of each stage is explicit in the repository layout and documentation.

## Language Surface

At a high level, the language surface currently combines:

- executable functions
- explicit type and contract surfaces
- module import and re-export rules
- deterministic data modeling features
- Logos-oriented declarative forms used by the broader system model

The repository docs keep these surfaces narrow and versioned. When a surface is only admitted on `main`, that distinction is expected to stay visible in roadmap and compatibility documents.

## PROMETHEUS Context

Semantic is developed in direct relation to the PROMETHEUS model. In repository terms, that includes:

- capability boundaries
- gate and runtime contracts
- state and audit ownership
- rule evaluation and declared rule effects
- host-call families admitted into execution

This is why the repository contains both language/toolchain crates and runtime-oriented crates. The implementation is intended to keep those boundaries explicit rather than implicit.

## Canonical Source Of Truth

This wiki is intentionally lightweight. The canonical source of truth remains the repository itself:

- implementation: [`main`](https://github.com/skulmakov-oss/Semantic-Language/tree/main)
- specifications: [`docs/spec/`](https://github.com/skulmakov-oss/Semantic-Language/tree/main/docs/spec)
- architecture: [`ARCHITECTURE.md`](https://github.com/skulmakov-oss/Semantic-Language/blob/main/ARCHITECTURE.md)
- language overview: [`docs/LANGUAGE.md`](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/LANGUAGE.md)
- roadmap: [`docs/roadmap/`](https://github.com/skulmakov-oss/Semantic-Language/tree/main/docs/roadmap)
- release notes: [`CHANGELOG.md`](https://github.com/skulmakov-oss/Semantic-Language/blob/main/CHANGELOG.md)

If repository docs and the wiki ever disagree, the repository should be treated as authoritative.

## Start Reading Here

For most readers, the shortest path through the project is:

- [README](https://github.com/skulmakov-oss/Semantic-Language/blob/main/README.md)
- [Architecture](Architecture)
- [Language Overview](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/LANGUAGE.md)
- [Formal Notes](Formal-Notes)
- [Execution Model](Execution-Model)
- [Glossary](Glossary)
- [Roadmap](Roadmap)
- [Backlog](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/backlog.md)
- [Compatibility Statement](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/compatibility_statement.md)
- [v1 Readiness](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/v1_readiness.md)
- [Runtime Validation Policy](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/runtime_validation_policy.md)

## Tooling

The main public CLI tools are:

- `smc` for compile, check, and run workflows
- `svm` for SemCode execution and disassembly

These are entrypoints into the broader toolchain rather than the whole repository surface by themselves.

## Releases And Compatibility

Published releases are listed here:

- [Releases](https://github.com/skulmakov-oss/Semantic-Language/releases)

For exact contract boundaries, compatibility notes, and stable-vs-main readings, prefer the repository documents over the wiki summary.

## Reading This Wiki

This wiki is meant to stay small and useful:

- as a landing page for new readers
- as a navigation layer into the real docs
- as a lightweight public map of the repository

It is not intended to become a second parallel documentation system.
