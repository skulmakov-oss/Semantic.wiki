# Execution Model

This page summarizes how the repository organizes the path from source text to
execution.

It is a reading guide for the staged model already documented in the
repository.

## 1. Source Program

The current executable reading is centered on deterministic function programs.

At source level, a program contributes several kinds of declarations, but not
all of them are executable entrypoints:

- executable functions
- nominal data declarations such as records and enums
- compile-time declaration families such as schemas

Execution begins at `fn main()` in the canonical executable path.

## 2. Frontend

The frontend stage is responsible for turning source text into admitted,
typed program structure.

Its work includes:

- parsing
- syntax normalization
- type checking
- module/import resolution
- source diagnostics

This stage owns the question: "is the source program admitted at all?"

## 3. Lowering To IR

After source-level admission, the program is lowered to IR.

At this point, source constructs are translated into a more mechanical form:

- explicit control flow
- explicit labels and branch paths
- more direct data movement
- lowered match and contract behavior

The goal is not to preserve source syntax, but to preserve source meaning in a
form that can be verified and emitted predictably.

## 4. Verification

IR is not treated as automatically executable just because it exists.

The repository keeps a verifier boundary so that malformed, inconsistent, or
otherwise non-admitted IR is rejected before bytecode execution.

This stage is part of the reason the execution story is described as
verifier-backed rather than parser-only.

## 5. Optimization Stages

The repository also contains optimizer-stage work, but it is treated as a
deterministic pass pipeline rather than an open-ended optimization space.

The important reading is:

- optimization has named stages
- those stages have documented ordering
- admitted rewrites are expected to preserve deterministic behavior

## 6. SemCode Emission

After lowering and verification, the program can be emitted as SemCode.

SemCode is the bytecode contract between the compiler side and the execution
side.

In practical reading, this means:

- bytecode format versions are explicit
- the header family matters
- compatibility is part of the public contract
- emission is a contract boundary, not just an internal detail

## 7. VM Execution

The VM executes admitted SemCode after format and structural validation.

This keeps execution inside an explicit boundary:

- malformed bytecode should be rejected
- verifier and format checks happen before run behavior
- runtime failure should surface as runtime/VM failure, not as silent host
  reinterpretation

## 8. Deterministic Evaluation Order

At source level, the repository documents deterministic evaluation order.

Current reading includes:

- binary expressions evaluate left to right
- call arguments evaluate left to right
- `match` scrutinee evaluates once before dispatch
- contract clauses run in declared source order at their admitted checkpoints

This matters because source semantics and runtime behavior are expected to
compose without hidden reorderings.

## 9. PROMETHEUS Runtime Context

The execution model extends beyond source and bytecode.

The repository also organizes:

- capabilities
- gates
- runtime sessions
- state transitions
- rule effects
- audit surfaces
- admitted host-call families

So the complete execution picture is:

```text
source contract
  -> IR contract
  -> SemCode contract
  -> VM/runtime contract
  -> state/audit/capability boundaries
```

## 10. Reading Rule

When reading the project, treat each stage as having its own owner and its own
admission boundary.

That is more accurate than treating the repository as a single undifferentiated
"compiler" or a single undifferentiated "runtime".

## Related Pages

- [Home](Home)
- [Project Origin](Project-Origin)
- [Architecture](Architecture)
- [Formal Notes](Formal-Notes)
- [Glossary](Glossary)
- [Roadmap](Roadmap)
