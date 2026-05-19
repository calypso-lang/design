# Calypso Design Document 1: Predictable (un)boxing and memory modalities

There are a few modalities associated with types:
- `ref imm T`: Any value that is immutable and passable as a stack/heap
  reference. It is indeterminate-boxed, so functions using it cannot
  rely on any properties with respect to its memory modality.
- `unique T`: Values of this type are unique; content within can be
  mutated locally, but it is not allowed to be aliased. It is
  guaranteed-unboxed (and internally passed as a `*mut T`).
- `T` (default): Values of this type are guaranteed-unboxed, and are
  passed by-value when possible, spilling to the stack and passed
  by-immutable-reference when necessary.
- `shared mut T`: Values of this type are mutable; content within can
  be mutated, and it is allowed to be aliased. It is always boxed.
- `shared imm T`: Values of this type are immutable; content within
  cannot be mutated directly, but sharing it will result in aliasing,
  not copying. It is always boxed.
- `ref mut T`: Any value that is mutable and passable as a stack/heap
  reference. Cannot be aliased. It is indeterminate-boxed, so
  functions using it cannot rely on any properties with respect to its
  memory modality.
- `ref mut? T`: Any value that is passable as a stack/heap
  reference. Cannot be aliased. It is indeterminate-boxed, so
  functions using it cannot rely on any properties with respect to its
  memory modality. Acts as a supertype of all other modalities ("top"
  modality).

These memory modalities form a relation over modality. For simplicity,
the typical subtyping symbol `<:` is used, as `forall M1 M2 T. (M1 <:
M2) -> (M1 T <: M2 T)` (i.e., modality subtyping is covariant in
regular subtyping)

Thus:
```
forall M. M <: M
  Typical reflexivity for subtyping.

forall M1 M2 M3. M1 <: M2, M2 <: M3 => M1 <: M3
  Typical transitivity for subtyping.

shared mut <: ref mut
  Boxed mutable values can be used where
  indeterminate-boxed mutable values are
  required.

unique <: ref mut
  Unboxed mutable values can also be used where
  indeterminate-boxed mutable values are required,
  as they can be spilled to the stack and passed by
  reference.

shared imm <: ref imm
  Boxed immutable values can be used where
  indeterminate-boxed immutable values are required.

(default) <: ref imm
  Unboxed immutable values can also be used where
  indeterminate-boxed immutable values are required,
  as they can be spilled to the stack and passed by
  reference.

unique <: ref imm
  Unboxed mutable values can also be used where
  indeterminate-boxed *immutable* values are required.
  They can be spilled to the stack and passed by
  reference, and escape analysis will prevent mutation
  within the duration of this subsumption.

ref imm <: ref mut?
  Immutable, indeterminate-boxed values can be used
  where optionally-mutable values are expected.

ref mut <: ref mut?
  Mutable, indeterminate-boxed values can be used
  where optionally-mutable values are expected.
```
