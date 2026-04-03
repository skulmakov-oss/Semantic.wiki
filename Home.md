# Semantic Language Wiki

Semantic is a Rust-like language and toolchain built around deterministic semantics, SemCode emission, verifier-backed execution, and the broader PROMETHEUS runtime model.

## Project Summary

This repository contains:

- the Semantic language frontend
- IR lowering and verification
- SemCode emission, VM execution, and disassembly
- CLI tools such as `smc` and `svm`
- PROMETHEUS runtime, state, rules, audit, and capability crates
- roadmap, architecture, and release-facing contract documentation

Semantic is not treated here as a generic language-first project. The focus is deterministic executable semantics, rule evaluation, state transitions, and explicit contract surfaces.

## Canonical Source Of Truth

This wiki is only a landing page.

The real source of truth is the repository itself:

- implementation: [`main`](https://github.com/skulmakov-oss/Semantic-Language/tree/main)
- specifications: [`docs/spec/`](https://github.com/skulmakov-oss/Semantic-Language/tree/main/docs/spec)
- architecture: [`ARCHITECTURE.md`](https://github.com/skulmakov-oss/Semantic-Language/blob/main/ARCHITECTURE.md)
- roadmap: [`docs/roadmap/`](https://github.com/skulmakov-oss/Semantic-Language/tree/main/docs/roadmap)
- release notes: [`CHANGELOG.md`](https://github.com/skulmakov-oss/Semantic-Language/blob/main/CHANGELOG.md)

If repository docs and the wiki ever disagree, prefer the repository.

## Start Here

- [README](https://github.com/skulmakov-oss/Semantic-Language/blob/main/README.md)
- [Architecture](https://github.com/skulmakov-oss/Semantic-Language/blob/main/ARCHITECTURE.md)
- [Roadmap Milestones](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/milestones.md)
- [Backlog](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/backlog.md)
- [Compatibility Statement](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/compatibility_statement.md)
- [v1 Readiness](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/v1_readiness.md)
- [Runtime Validation Policy](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/runtime_validation_policy.md)

## Tooling

Main command-line tools:

- `smc` - compile, check, and run Semantic programs
- `svm` - execute and disassemble SemCode artifacts

## Release Reading

Published stable releases are listed here:

- [Releases](https://github.com/skulmakov-oss/Semantic-Language/releases)

For exact contract boundaries, release-facing compatibility, and stable-vs-main differences, use the repository docs rather than this wiki.

## Project Position

The repository organizes work around:

- explicit ownership
- narrow, slice-based delivery
- deterministic runtime behavior
- compatibility honesty
- forward-only widening decisions

## Note

This wiki intentionally stays lightweight. It is a navigation layer, not a second documentation system.
