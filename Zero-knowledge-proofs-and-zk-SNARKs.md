Let's consider the following example of a Zero-Knowledge proof protocol:

Suppose Alice has two (very large) graphs $G_1$ and $G_2$ that she knows are isomorphic (she has an 
explicit isomorphism on hand). She wants to convince Bob that they are isomorphic without revealing
to him the explicit isomorphism. A zero-knowledge protocol for this program can be described below:

Alice chooses a random permutation of the vertices of $G_1$, say $\pi$, and applies the permutation
to yield a graph $G' = \pi(G_1)$. She sends the graph to Bob.

Bob now chooses a random number: $i = 1$ or $2$, and sends that number to Alice. He expects back
from Alice a permutation taking $G'$ to $G_i$. If Alice did not already know the isomorphism between
$G_1$ and $G_2$, if Bob makes enough of these demands it would be computationally very hard for
Alice to fool Bob with the correct answer each time.

But Alice does know the isomorphism $\phi : G_1 \to G_2$! If Bob chooses $i = 1$, she simply sends 
$\pi$. This exactly satisfies $\pi(G_1) = G'$. If Bob chooses $i = 2$ then Alice sends the the
composition $\pi \circ \phi^{-1}$. This also satisfies the desired property:

$G_2 \overset{\phi^{-1}}{\to} G_1 \overset{\pi}{\to} G'$

This protocol can be repeated a number of times with Alice choosing a different permutation $\pi$
each time, and as long as the number of repetitions is small compared to $V!$ ($V$ being the 
number of vertices of the graphs $G_1$ and $G_2$) the risk that Bob can reverse engineer the
isomorphism $\phi$ is bounded and small.

Of course a "zero knowledge proof protocol" is rigorously defined, and to prove the above constitutes
such a protocol we need to establish three facts: 
  1. Completeness: Alice can always satisfy the verifier challenge with minimal computation effort
     on her part
  2. Soundness: If $G_1$ and $G_2$ are not actually isomorphic, then Alice may be able to trick Bob,
     but she would only be able to do so with probability $\frac{1}{2}$. 
  3. Zero-knowledge: A protocol being zero-knowledge is defined in relation to a third actor, 
     referred to as a _simulator_. In order to verify this part it is necessary to show that a
     hypothetical simulator that has been keeping track of the transmissions between Alice and Bob
     does not gain any computational power. This is treated in more detailed in some of the
     references below.

### Other zero-knowledge proof examples:

* Schnorr Signatures
  
  Given $N$, and $x, y \in \mathbb Z_N$, Schnorr signature protocols allow Alice to convince Bob she
  can fined some $a$ for which $x^a \equiv y \mod N$. This i

* Graph 3-coloring

  Given a graph $G$, Alice wants to convince Bob that she knows a 3-coloring for $G$ without revealing
  what the exact 3-coloring is. 

* Zero Knowledge Range Proofs

  Alice has some natural number $x$, and wants to convince Bob it is in some interval range $[a, b]$,
  without revealing $x$. 

Some good references: 

* https://crypto.stanford.edu/pbc/notes/crypto/zk.html
  * short
* https://www.cs.princeton.edu/courses/archive/fall07/cos433/lec15.pdf
  * longer, but only goes through one example
* https://people.cs.georgetown.edu/jthaler/ProofsArgsAndZK.pdf
  * incredibly thorough, but long
* https://info.cs.st-andrews.ac.uk/student-handbook/files/project-library/cs4796/gf45-Final_Report.pdf
  * someone's master's thesis? good intro

### zk-SNARKs