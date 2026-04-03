# Architecture

This page is a compact architectural reading of the Semantic repository.

It is meant to help readers understand the structure of the project before they
dive into individual crates or specification files.

For exact technical contract language, the repository remains authoritative:

- [ARCHITECTURE.md](https://github.com/skulmakov-oss/Semantic-Language/blob/main/ARCHITECTURE.md)
- [docs/spec/](https://github.com/skulmakov-oss/Semantic-Language/tree/main/docs/spec)

## Architectural Reading

The repository is organized as a staged semantic toolchain with explicit
runtime boundaries.

At a high level, the project includes:

- source language parsing and analysis
- source typing and diagnostic ownership
- lowering to IR
- IR verification and deterministic optimization stages
- SemCode emission
- VM execution and disassembly
- PROMETHEUS runtime, state, rules, audit, and capability boundaries

This means the architecture is not only a compiler pipeline. It is a connected
system where language admission, bytecode admission, runtime admission, and
release-facing contract reading all live together.

## Layered View

One useful way to read the repository is as a layered model.

### 1. Source Layer

The source layer owns:

- syntax
- module/import behavior
- type checking
- function contracts
- source-level data modeling

This is the layer where the repository decides whether a source program is
admitted at all.

### 2. IR Layer

The IR layer owns:

- normalized program form
- explicit control flow
- verifier-facing structure
- deterministic optimizer stages

This layer stands between the source program and bytecode emission.

### 3. SemCode Layer

The SemCode layer owns:

- bytecode headers and format families
- compatibility-relevant emission rules
- compiler-to-runtime binary contract

In architectural terms, this is the boundary where admitted source meaning
becomes a concrete executable artifact.

### 4. VM Layer

The VM layer owns:

- execution of admitted SemCode
- disassembly
- bytecode validation at runtime boundary
- runtime failure isolation

The architectural idea here is that execution remains inside an explicit and
bounded machine model.

### 5. PROMETHEUS Boundary Layer

The repository also includes runtime-oriented ownership for:

- ABI
- capabilities
- gates
- state
- audit
- rules
- host-call admission

So the project architecture is not limited to a language frontend and backend.
It also carries the runtime-facing boundary model in explicit crates and docs.

## Ownership Style

The repository is deliberately organized around explicit ownership.

In practice, that means:

- each stage has named owner crates
- contract changes are expected to show up in code, spec, diagnostics, and
  roadmap reading together
- widening is expected to happen through explicit scope decisions rather than
  through accidental drift

This ownership style is one of the reasons the repository includes both code
and a comparatively large documentation surface.

## Deterministic Design

Determinism appears at several architectural levels:

- source evaluation order
- lowering order
- optimizer stage order
- bytecode versioning
- runtime validation before execution
- release-facing compatibility wording

This is not a separate subsystem. It is one of the cross-cutting rules that
connect the architecture as a whole.

## Data And Contract Surfaces

The repository architecture also includes explicit contract-oriented surfaces
for:

- nominal records and enums
- schemas
- generated API and wire artifacts
- validation plans
- rollback and persistence artifacts
- rule effect declarations and runtime execution slices

These are part of the architecture because they connect language-level meaning
to boundary-level and runtime-level responsibilities.

## Reading The Repository

A practical way to read the repository is:

1. start with the public contract docs
2. identify the owner crate for the relevant surface
3. distinguish source-level semantics from runtime-level semantics
4. distinguish published stable reading from widened `main`, when relevant

This reading style is usually more accurate than treating the project as a
single undifferentiated language implementation.

## Related Pages

- [Home](Home)
- [Project Origin](Project-Origin)
- [Formal Notes](Formal-Notes)
- [Execution Model](Execution-Model)
- [Glossary](Glossary)
- [Roadmap](Roadmap)
