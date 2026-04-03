# Glossary

This page collects short working definitions for recurring project terms.

The goal is orientation, not a second specification. For exact contract
language, prefer the repository docs under `docs/spec/` and `docs/roadmap/`.

## Semantic

The name of the language and repository program. In this project, it refers to
the connected language, toolchain, bytecode, VM, runtime-boundary, and
documentation effort maintained in one repository.

## SemCode

The bytecode contract emitted by the compiler side and consumed by the VM side.

SemCode is not just a file format label. It is the explicit boundary between
admitted compilation output and runtime execution.

## Quad

A first-class four-valued semantic logic type.

The current source-level carrier is:

```text
Q = { N, F, T, S }
```

Repository docs treat `quad` as distinct from ordinary `bool`.

## Bool

The ordinary binary condition type:

```text
B = { false, true }
```

In the current source contract, `if` branches operate on `bool`, not directly
on `quad`.

## Fx

A fixed-point-oriented numeric family used in the repository as a distinct
typed value family.

Current docs distinguish between the published stable reading of `fx` and
widened post-stable work on `main`.

## Record

A nominal data declaration family.

In the current contract, records are identified by declared name rather than by
structural coincidence alone.

## Enum

A nominal algebraic data declaration family with named variants.

Enums participate in typed construction and match behavior through the current
admitted source surface.

## Schema

A compile-time declaration family used for boundary/model contracts.

Current repository wording treats schemas as declaration-level metadata and
contract structure rather than ordinary executable runtime value families.

## Validation Plan

A deterministic derived validation surface built from admitted schema and type
information.

This is part of the boundary/model contract layer rather than the ordinary
source runtime carrier layer.

## Contract Surface

The exact admitted public behavior of some repository area at a given point in
time.

Examples include:

- source syntax surface
- type surface
- function contract surface
- bytecode/version surface
- host-call admission surface

The phrase is used to keep scope explicit and avoid accidental widening.

## Ownership

The rule that a specific crate, stage, or document family is the canonical home
for a given responsibility.

Ownership is a recurring organizing principle in this repository.

## Scope Checkpoint

A formal narrowing step that records:

- what a track includes
- what it excludes
- what counts as done
- what remains a non-commitment

Scope checkpoints are used before wider implementation work.

## Stable Line

The published release line with its own explicit compatibility reading.

This is not the same thing as whatever `main` currently admits.

## Widened Main

Repository `main` after post-stable work has admitted surfaces that are newer
or wider than the currently published stable release.

The project keeps this distinction explicit in roadmap and compatibility docs.

## PROMETHEUS

The broader system/runtime model within which Semantic is developed.

In repository terms, this includes runtime-facing ownership such as:

- ABI
- capabilities
- gates
- runtime sessions
- state
- rules
- audit
- admitted host-call families

## Host Call

An admitted runtime-facing call family at the PROMETHEUS boundary.

Host calls are not treated as an unbounded escape hatch. They are admitted
through explicit ownership, verification, runtime handling, and compatibility
reading.

## Rule Effect

A declared rule-side effect family that may be carried by rule definitions and,
when admitted, executed by the runtime.

The repository treats these as explicitly scoped semantic/runtime surfaces.

## Release Maintenance

The ongoing work required to keep release-facing documents, compatibility
statements, and validation gates aligned with the actual repository state.

This is not the same thing as opening a new feature track.

## Deterministic

A recurring project property meaning that evaluation, validation, rewriting, or
execution should not depend on hidden nondeterministic behavior.

The repository uses the term across source semantics, optimizer stage ordering,
bytecode handling, runtime behavior, and release validation.

## Related Pages

- [Home](Home)
- [Project Origin](Project-Origin)
- [Formal Notes](Formal-Notes)
- [Execution Model](Execution-Model)
- [Architecture](Architecture)
- [Roadmap](Roadmap)
