# Project Origin

This page gives a short background note on how the Semantic repository is
organized as a project.

It is not a biography page and it is not a second roadmap. Its purpose is to
make the project’s origin and stewardship legible in neutral terms.

## Origin

Semantic is an original project by
[skulmakov-oss](https://github.com/skulmakov-oss).

From the beginning, the repository has been shaped as a connected program of
work rather than as a loose collection of unrelated experiments. That is why
the language surface, toolchain, runtime boundaries, roadmap notes, and
release-facing contract documents live together in one repository.

## Repository-As-Program

One of the visible structural decisions in Semantic is that implementation and
contract reading are kept close to each other.

In practice, this means the repository contains:

- language and frontend crates
- IR, verifier, and VM crates
- PROMETHEUS runtime-oriented crates
- roadmap and milestone documents
- compatibility and release-facing notes

This layout makes it easier to read the project not only as source code, but as
an explicit record of what is currently admitted, what is versioned, and what
is intentionally left outside the current contract.

## Stewardship

Project stewardship is visible at repository level.

That stewardship includes:

- maintaining the main implementation line
- keeping roadmap and scope notes aligned with actual landed work
- keeping release-facing compatibility wording honest
- widening surfaces only through explicit scope decisions

This is why authorship in Semantic is not only a historical note. It also
remains visible in the way the repository is curated and documented.

## Development Style

The repository has consistently been organized around a few recurring working
rules:

- narrow scope checkpoints before widening a surface
- small slice-based delivery rather than broad undifferentiated changes
- explicit ownership by crate, stage, or contract boundary
- deterministic execution and validation boundaries
- release honesty between published stable lines and current `main`

These rules are part of the project’s working method, not a separate manifesto.

## Why This Page Exists

Without a short origin page, readers can see the technical structure of the
repository but not the fact that it is maintained as one authored system.

This page fills that gap in a minimal way:

- who the project originates from
- how the repository is curated
- why implementation, documentation, and roadmap material are intentionally
  kept together

## Related Reading

- [Home](Home)
- [Execution Model](Execution-Model)
- [Formal Notes](Formal-Notes)
- [Architecture](https://github.com/skulmakov-oss/Semantic-Language/blob/main/ARCHITECTURE.md)
- [Roadmap Milestones](https://github.com/skulmakov-oss/Semantic-Language/blob/main/docs/roadmap/milestones.md)
