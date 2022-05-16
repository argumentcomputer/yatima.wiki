## Welcome to the yatima-lang wiki!

The end goal of this repository is to provide an environment that can
* Typecheck [Lean 4](https://leanprover.github.io/) declarations in constant time and space with [Lurk](https://github.com/lurk-lang) and to
* Generate a cryptographic hash for each of those Lean 4 declarations via content addressing by using the [IPLD](https://ipld.io/) protocol

We're going to briefly cover those terms soon, but first let's understand the consequences of what we're aiming at.

Let's use the Lean's mathematical library, [mathlib](https://github.com/leanprover-community/mathlib) as an example. It currently takes over 4 hours to be compiled (typechecked) by the Lean 3 kernel (as of the moment this is being written).