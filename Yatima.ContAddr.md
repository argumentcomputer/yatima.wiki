This module is responsible for content-addressing an instance of `Lean.Environment`, which is the result of a `Lean.runFrontend` pass.

By "content-addressing" we mean to extract the essential information from the Lean environment and separate it in two segments: anon and meta data. To illustrate it, consider the following inductive types:

```lean
inductive Nat | zero | succ : Nat → Nat
inductive Cat | nope | next : Cat → Cat
```

Even though `Nat` and `Cat` are different types with different constructors, they have the same structure:
* No arguments
* The first constructor has no arguments
* The second constructor has one argument... a term of itself
* No other constructor

Thus, after we strip their names, we expect to end up with the same **anon**ymized data, whose hash should coincide. Then, the meta data is what we would need in order to recover the original Lean environment given the respective anon counterpart.

## What's inside a `Lean.Environment`?