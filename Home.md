## Welcome to the yatima-lang wiki!

The end goal of this repository is to:
* Independently evaluate and typecheck [Lean 4](https://leanprover.github.io/) programs with a kernel implemented both in Rust and Lean 4
* Content-address every Lean 4 environment, declaration, expression and universe level via using the [IPLD](https://ipld.io/) data format, with a name-irrelevant representation similar to the [Unison language](https://www.unison-lang.org/learn/the-big-idea/)
* Compile Lean programs to the [Lurk](https://github.com/lurk-lang/) zk-SNARK language, so that we can generate zero-knowledge proof, which can be verified in constant-time and space, that a Lean program `f`, with input `x`, evaluates to `y`
* Compile the Yatima typechecker itself to Lurk, so we can generate zero-knowledge proofs that our Lean typechecker, with inputs `env : Yatima.Environment` and `const : Yatima.Constant`, returns successfully without error. For example, we can produce a cryptographic witness that some definition `def foo : M := N` correctly typechecks, which can be validated without re-running the typechecker.

This will enable us to produce a succinct and efficiently verifiable correctness certificate for e.g. [Lean's mathematical library](https://github.com/leanprover-community/mathlib) (and for each of its declarations) once it's ported to Lean 4, which currently takes over [4 hours](https://mathlib-bench.limperg.de/commit/4cf20164ef3c8028c29329e75738ea93ae97a54b) to be typechecked by the Lean 3 kernel (as of May '22).

### Execution plan

1. Since we want to build on top of Lean 4 source files, we can take advantage from the fact that its API becomes available for any Lean 4 code that does `import Lean`. Thus, we are creating an application in Lean 4 to make use of its `Lean.Elab.runFrontend` function, which can parse the source files and instantiate `Lean.Environment` for us.

2. With a `Lean.Environment` at hand, we can translate its declarations to our own content-addressed `Yatima` types, such as `Yatima.Expr`, `Yatima.Univ` etc, outputting a `.ya` file

3. Then we can have our `Yatima` types typechecked with our own Rust/Lean 4 kernels

4. We will also be able to generate `Lurk` programs from `Yatima` types

### Learning resources

* Created by the team
    * [Yatima Presentation](https://github.com/yatima-inc/yatima-lang/files/8707447/yatima-presentation.pdf)
    * [Inductive types in Lean 4](Inductive-types-in-Lean-4)
    * [Universe levels in Lean 4](Universe-levels-in-Lean-4)
    * [IPLD and CID](IPLD-and-CID)
    * [Zero knowledge proofs and zk-SNARKs](Zero-knowledge-proofs-and-zk-SNARKs)
    * [An example of content addressing Universes](An-example-of-content-addressing-Universes)

* Official documentation
    * [Lean 4](https://leanprover.github.io/documentation/)
    * [IPLD](https://ipld.io/docs/)
    * [Lurk](https://github.com/lurk-lang/lurk/blob/master/spec/index.md)

* Literature, books, repositories, videos, pages etc
    * [Curry–Howard correspondence](https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence)
    * [A presentation about Lurk](https://www.youtube.com/watch?v=iQkedSqQH34&t=708s)
    * [Type-Directed Partial Evaluation](https://www.researchgate.net/publication/2302111_Type-Directed_Partial_Evaluation)
    * [Checking Dependent Types with Normalization by Evaluation: A Tutorial](https://davidchristiansen.dk/tutorials/nbe/#%28part._.Further_.Reading)
    * [pi-forall](https://github.com/sweirich/pi-forall/tree/2022)
