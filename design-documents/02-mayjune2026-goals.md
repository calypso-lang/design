# Calypso Design Document 2: Goals for May/June 2026

This document outlines the implementation target (the design I want to
implement) for May/June of 2026.

This is not the final design of the language, but is a small subset
that I feel is feasible to implement within this timeframe.

- Primitive types and basic operations on them
  - `{U,}Int{8,16,32,Size}`
  - `String`: UTF-8 string. Nothing other than concatenation at this
    point, as well as basic conversions to strings for other
    primitives.

	> [!NOTE]
	>
	> Full Unicode support is not part of this implementation target.
  - `Bool`
  - `Array[T]` (this will currently be special-cased syntax, but will
    eventually be a "magic" generic type)
  - Tuples (syntax to be solidified later)
- Custom-definable algebraic data types, constructors, trivial pattern
  matching on sums only (no nesting, alternatives, or if-guards)
  - Records
  - Sums
- Functions
  - > [!NOTE]
    >
    > Closures will **not** be implemented as part of this
    > target. More design work regarding their implementation is
    > required.
  - Basic, non-generic function definitions.

The initial target for May/June 2026 will be an SSA IR. I may hold off
on compiling it with Cranelift until a later date; this depends on how
much time I feel I have and how the goals are progressing.
