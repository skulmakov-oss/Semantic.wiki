# Formal Notes

This page gives a compact mathematical reading of several Semantic concepts.

It is an explanatory layer, not a second source of truth. For exact admitted
contract surfaces, use the repository spec under `docs/spec/`.

## 1. Program As A Staged Mapping

One useful way to read the toolchain is as a sequence of total or partially
admitted transformations:

```text
source
  -> parse
  -> typecheck
  -> lower to IR
  -> verify
  -> emit SemCode
  -> execute in VM/runtime
```

In compact notation:

```text
Exec(P) = VM(Emit(Verify(Lower(Check(Parse(P))))))
```

The exact internal representation changes by layer, but the public reading is
that each phase has an explicit owner and an explicit admission boundary.

## 2. Core Value Families

At source level, the repository currently treats several carrier families as
central:

- `bool`
- `quad`
- integer families such as `i32` and `u32`
- floating-point `f64`
- fixed-point `fx`

### Bool

The ordinary binary condition carrier can be read as:

```text
B = { false, true }
```

Branch selection through `if` is defined over `bool`.

### Quad

The semantic four-valued carrier is:

```text
Q = { N, F, T, S }
```

Repository docs describe `quad` as a first-class semantic logic type with four
distinguishable values. The current source contract admits:

- equality on `quad`
- implication and other quad-oriented logical operators
- `match` over `quad`

The important source rule is that `quad` is not used directly as an `if`
condition. A branch predicate must still be `bool`, so source code uses
explicit comparison when it needs a yes/no test:

```text
if state == T { ... }
```

This keeps the distinction between a four-valued semantic carrier and an
ordinary binary branch predicate visible in source.

## 3. Function Contracts As Predicates

The current function-contract surface can be read as predicate families over
inputs and outputs.

For a function with parameter environment `x` and optional result `r`:

- `requires(p)` means an entry predicate `p(x)`
- `ensures(q)` means an exit predicate `q(x, r)`
- `invariant(i)` means a first-wave predicate checked at entry and/or exit

In compact reading:

```text
requires  : x -> bool
ensures   : (x, r) -> bool
invariant : x -> bool      or      (x, r) -> bool
```

This is still a narrow contract model. It is not a general proof system and it
does not imply loop invariants, mutation-point invariants, or arbitrary effect
reasoning.

## 4. Typed Refinement Reading

Several current surfaces are easier to read as refinements rather than new VM
carriers.

### Units Of Measure

Measured numerics can be read as:

```text
T[u]
```

where:

- `T` is an existing numeric family such as `i32`, `u32`, `f64`, or `fx`
- `u` is a unit symbol

At source level, this affects typing and compatibility checks. At execution
level, the first-wave contract erases the unit annotation after semantic
validation and reuses the existing numeric carrier.

### Schemas

Schemas can be read as compile-time declarations that describe structure and
boundary contracts. In current repository wording, they are declaration
families rather than executable runtime value families.

## 5. Nominal Data Reading

Nominal records and enums are currently read by declared identity, not by
structural coincidence.

That means two declarations with the same visible field or variant shape are
still distinct if their declared names differ.

This nominal reading matters for:

- source type checking
- match coverage
- schema references
- generated contract surfaces

## 6. Determinism

Several repository rules can be summarized as determinism constraints:

- source evaluation order is explicit
- lowering order is explicit
- validation happens before execution
- admitted optimizer behavior is deterministic and stage-bounded
- widening is expected to be versioned and documented

This is one of the reasons the repository keeps close alignment between code,
spec, diagnostics, and roadmap notes.

## 7. Reading Limits

These notes are intentionally compact and neutral.

They should be read as orientation, not as a replacement for:

- the language spec in `docs/spec/`
- release-facing compatibility notes
- roadmap and milestone documents

## Related Pages

- [Home](Home)
- [Project Origin](Project-Origin)
- [Architecture](Architecture)
- [Execution Model](Execution-Model)
- [Glossary](Glossary)
- [Roadmap](Roadmap)
