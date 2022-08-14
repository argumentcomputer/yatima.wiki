# Encoding Lean constants

This file defines the datatypes used to encode Lean constants: axioms, theorems,
definitions, inductives etc.

As with universes and expressions, we have datatypes for IPLD and for
typechecking/transpilation.

## Encoding for IPLD

Most constants are straightfoward to encode. The tricky cases are inductives and
definitions, mostly due to the fact that those can be declared in mutually
recursive blocks.

For generality, we're encoding every definition and inductive in mutual blocks,
even in the standalone cases. Then we create "projections" that can point to the
original declarations by keeping a reference to the encoded block and the index
of the declaration inside the mutual block.

There are, however, some particularities to each case.

### Encoding definitions


### Encoding inductives


## Encoding for typechecking and transpilation

In this case, there's no need for indirect references via CID. We can encode
everything with direct references, avoiding the searches that would make
typechecking a lot slower than it needs to be.