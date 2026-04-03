# Roadmap

This page summarizes the roadmap reading of the Semantic repository.

It is not a replacement for the repository roadmap files. It is a compact map
for readers who want to understand what has been established already and how
the project organizes future widening.

The authoritative roadmap documents remain:

- [milestones.md](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/milestones.md)
- [backlog.md](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/backlog.md)
- [v1_readiness.md](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/v1_readiness.md)
- [compatibility_statement.md](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/compatibility_statement.md)

## Roadmap Reading

The repository roadmap is organized less as a list of isolated features and
more as a sequence of contract and ownership layers.

At milestone level, the current reading is:

- repository discipline and ownership baseline
- core contract and verifier-backed execution baseline
- language completion baseline
- platform/spec formalization baseline
- PROMETHEUS boundary baseline
- semantic runtime baseline
- release and validation baseline

This makes the roadmap read as a staged maturation program rather than a flat
feature queue.

## Current Baseline

At a high level, the repository already contains:

- a staged language/toolchain path
- SemCode emission and VM execution
- verifier-backed admission
- explicit public CLI ownership
- specification bundle under `docs/spec/`
- roadmap and release-facing compatibility documents
- PROMETHEUS ABI, capability, runtime, state, rules, and audit ownership

In roadmap terms, that means the foundation is not a planning-only state. The
repository already carries substantial admitted implementation and validation
surface.

## Stable Reading And Mainline Reading

The roadmap also distinguishes between:

- the published stable line
- the current `main` branch

This distinction matters because the repository uses forward-only widening
decisions. Some surfaces may be present on `main` before they are reflected in
a later published stable release.

That is why roadmap reading in this repository is closely linked to:

- release notes
- compatibility statement
- readiness documents

## Working Method

A recurring roadmap pattern in the repository is:

1. scope checkpoint
2. narrow slice-based implementation
3. spec/tests/compatibility sync
4. freeze or close-out reading

This means roadmap progress is usually expressed through:

- explicit ownership
- narrow increments
- formal close-out steps
- honest release-facing wording

## Completed Baseline Areas

In broad terms, the repository has already established baseline work in:

- language/toolchain ownership
- runtime admission and validation
- public CLI and version-contract formalization
- PROMETHEUS boundary crates
- semantic runtime owner split
- release validation and compatibility discipline

The exact historical sequence is better read in the repository roadmap files,
but the important point is that these are no longer just proposed areas.

## Backlog Reading

The backlog should be read carefully.

Not every non-admitted surface is a forgotten or unfinished bug. The repository
often distinguishes between:

- active development tracks
- intentionally narrow first-wave surfaces
- ongoing release-maintenance discipline

This distinction keeps the roadmap cleaner and makes it easier to separate:

- what is actively being widened
- what is intentionally kept narrow
- what is simply being maintained honestly as part of the published line

## Practical Use

If you are reading the roadmap to understand the project, the shortest route is:

1. read the milestone file for structural position
2. read backlog for current and future widening candidates
3. read readiness and compatibility docs for release-facing truth

That combination gives a more accurate picture than any single roadmap page by
itself.

## Related Pages

- [Home](Home)
- [Architecture](Architecture)
- [Project Origin](Project-Origin)
- [Formal Notes](Formal-Notes)
- [Execution Model](Execution-Model)
- [Glossary](Glossary)
