## Welcome to the Yatima wiki!

Yatima is meant to ultimately produce [Lurk](https://lurk-lang.org/) proofs of typechecking for Lean 4 declarations (definitions, theorems etc) by running a Lean 4 typechecker written in Lurk. Developing such typechecker, however, is a tricky task and this Wiki aims to clarify how we are doing it.

Before we go over the details, let's enumerate some properties we want the Yatima stack to have:
* The typechecker implementation should be type-safe
* The typechecker should be efficiently testable over arbitrarily vast input that's already written out there, such as Lean 4's `Init` lib
* The proofs of typechecking should be name-irrelevant, so names of variables, definitions, theorems, types, universes etc shouldn't affect the resulting Lurk proofs
* Processed Lean 4 code should generate data that's efficiently shared via IPFS
* Previous computational efforts should be cached for future use

The general strategy to achieve those goals is:
1. Content-address Lean 4 sources with anonymized names, generating Yatima IR data
2. Build a typechecker in Lean 4 that consumes data linked by hashes (semantically equivalent to the commit hashes that Lurk uses)
3. Transform Yatima IR data into the data format that can be consumed by such typechecker
4. Build a `Lean 4 → Lurk` compiler and compile the typechecker to Lurk

We can cross-out the first bullet point because the typechecker is originally written in Lean 4, so type-safety is given. Now let's go deeper and explore the remaining goals.

Each item mentioned in the strategy above corresponds to a module in the `yatima` repository, namely
1. [`Yatima.ContAddr`](Yatima.ContAddr)
2. [`Yatima.Typechecker`](Yatima.Typechecker)
3. [`Yatima.Commit`](Yatima.Commit)
4. [`Yatima.CodeGen`](Yatima.CodeGen)

Such modules are then tied together by the Yatima CLI, whose commands are mentioned in the README.