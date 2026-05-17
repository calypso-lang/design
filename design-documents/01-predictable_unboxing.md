# Calypso Design Document 1: Predictable (un)boxing and memory modalities

N.B. content in immutable values can be mutated with escape hatches
like Cell, but that is out of the scope of this document.

(Revision 2026-05-17: should inner mutation be allowed at all?  It
would require boxing or `unique T` so it may need to be for those
types only)

There are a few modalities associated with types:
- `imm T` (default; the compiler decides between `value T` and `shared
  imm T`): Any value that is immutable and passable as a stack/heap
  reference. It is indeterminate-boxed, so functions using it cannot
  rely on any properties with respect to its memory modality.
- `unique T`: Values of this type are unique; content within can be
  mutated locally, but it is not allowed to be aliased. It is
  guaranteed-unboxed (and internally passed as a `*mut T`).
- `value T`: Values of this type are unique; content within cannot be
  mutated directly, aliasing is allowed. It is guaranteed-unboxed, and
  the compiler decides whether to pass by value or by stack reference.
- `shared mut T`: Values of this type are mutable; content within can
  be mutated, and it is allowed to be aliased. It is always boxed.
- `shared imm T`: Values of this type are immutable; content within
  cannot be mutated directly, but sharing it will result in aliasing,
  not copying. It is always boxed.
- `mut T`: Any value that is mutable and passable as a stack/heap
  reference. Cannot be aliased. It is indeterminate-boxed, so
  functions using it cannot rely on any properties with respect to its
  memory modality.
- `mut? T`: Any value that is passable as a stack/heap
  reference. Cannot be aliased. It is indeterminate-boxed, so
  functions using it cannot rely on any properties with respect to its
  memory modality. Acts as a supertype of all other modalities ("top" modality).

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

shared mut <: mut
  Boxed mutable values can be used where
  indeterminate-boxed mutable values are
  required.

unique <: mut
  Unboxed mutable values can also be used where
  indeterminate-boxed mutable values are required,
  as they can be spilled to the stack and passed by
  reference.

shared imm <: imm
  Boxed immutable values can be used where
  indeterminate-boxed immutable values are required.

value <: imm
  Unboxed immutable values can also be used where
  indeterminate-boxed immutable values are required,
  as they can be spilled to the stack and passed by
  reference.

unique <: imm
  Unboxed mutable values can also be used where
  indeterminate-boxed *immutable* values are required.
  They can be spilled to the stack and passed by
  reference, and escape analysis will prevent mutation
  within the duration of this subsumption.

imm <: mut?
  Immutable, indeterminate-boxed values can be used
  where optional-mutable values are expected.

mut <: mut?
  Mutable, indeterminate-boxed values can be used
  where optionally-mutable values are expected.
```


## Old Design Notes

(primitive types TBD, just using rust-y syntax for them)
```rs
type Vector[T] = {
  mut len: usize,
  mut cap: usize,
  mut data: Array[T]
}

type FieldAttrs = {
  a: usize, // maybe-immutable, maybe-not
  mut b: usize, // must-mutable
  imm c: usize, // must-immutable
}

// Assume regular operations are implemented and T
// is some concrete type with a `new` function.

fn pure_local_mut(v: Vector[T]) -> Vector[T] do
  let v = uniq v
  v.push(T.new())

  // Assume frobnify doesn't let v escsape, so no copy nor boxing is inserted
  frobnify(v)
  // Assume frobnify_may_escape stores v in some global array, for example
  // frobnify_may_escape(v)
  // ^^^^^^^^^^^^^^^^^^^^^^ error:
  // hint: use `??? v` or `copy(v)` to avoid potentially unnecessary
  //       heap allocation, if the called function does not need to
  //       mutate in-place,
  frobnify_may_escape(imm v)

  // Frozen implicitly from `mut Vector[T]` to `Vector[T]` by return.
  v
end

// Question: how to deal with input parameters?
// `v` may be boxed, but can it also not?
// should `mut T` always be boxed?
fn outer_mut(v: mut Vector[T]) do
  v.push(T.new())
end

// To expand on the above Q, consider:
fn q1(v: Vector[T]) do
  let v = mut v // : mut Vector[T]
  let v0_old = v[0]
  replaces_v0_in_place(v)
  assert(v[0] != v0_old)
end

fn inner_mut(v: Vector[mut T]) do
  v[0].foo += 1
end

fn inner_outer_mut(v: mut Vector[mut T]) do
  v[0].foo += 1
  v.push(T.new())
end

fn immut(v: Vector[T]) do
  // does something with v but doesn't mutate
end

fn subtyping() do
  let ii: Vector[T] = // ...
  let im: Vector[mut T] = // ...
  let mm: mut Vector[mut T] = // ...
  let mi: mut Vector[T] = // ...
  // these work; others of [im]{2} don't
  inner_mut(im); inner_mut(mm)
  outer_mut(mm); outer_mut(mi)
  immut(ii); immut(im); immut(mm); immut(mi)
  inner_outer_mut(mm) // mm only
end
```
