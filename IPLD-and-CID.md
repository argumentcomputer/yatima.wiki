IPLD Stands for **I**nter**p**lanetary **L**inked **D**ata. It is described on the repository's
[`README.md`](https://github.com/ipld/ipld) as "a series of standards and formats for describing
data in a content-addressing-emphatic way."

It is not too dissimilar from data formats like [JSON](https://www.json.org/json-en.html) or 
[CBOR](https://www.rfc-editor.org/rfc/rfc8949.html). What makes the data format _linked_ is that it
natively supports:

   1. encoding and decoding (a **codec**) of a block of data into a unique **CID**
   2. CID links being embedded in one block pointing to the CIDs for other blocks. 

Before we continue describing IPLD, let us take a detour to understand how CIDs can be generated and
parsed. In its most basic form a CID is an abstract datatype built out of two parts: the _multicodec_,
and the _multihash_. Very briefly, the multihash is a hash of the constituent data structure of the
block, and the multicodec is additional data used that helps decode the rest of the block. 

A CID is a binary identifier calculated from any piece of data. It is an identifier for the _content_
of the data, and not any location to find it. The encoding scheme for CID follows the 
[Type-length-value](https://en.wikipedia.org/wiki/Type%E2%80%93length%E2%80%93value) structure. In
particular it begins with the _multicodec_ substring encodes various identifiers describing the type
of data that follows, followed by a string of bits describing the length, and finally ending with the
actual (hashed) data. 

The kinds of data included in the multicodec are
  * The version of CID (to allow for back-wards compatibility)
  * The type of hash function used to calculate the multihash
  * The format used to encode the data (CBOR, JSON, and Protobuf)
  * An identifier describing the base encoding used for the plaintext representation. 
  
It seems like in practice the two cases to distinguish are CIDs that start with `Qm` and represent
version 0 CIDs and `bafy` which represent version 1 CIDs. More specifically `bafy...` is a base32
representation of a `DAG-PB` format, hashed with the sha2-256 hash function.

Returning to IPLD, `DAG-PB` is one of the IPLD formats that can be encoded using the CID standard.
Others include `DAG-JSON` and `DAG-CBOR`. The `DAG` stands for directed acyclic graph, which is
precisely the primitive data-structure that is generated in this scheme with links between CIDs.

### An explanation on DAGs

Suppose some block of data `A` contains a CID linking to another block `B`. For example, in the
`DAG-JSON` standard this can be implemented as `A` having a primitive `JSON` sub-object
`{ "/" : "baf..." }` where `baf...` is the CID of block `B`. On the other hand, it is impossible
(this is too strong a claim) for `B` to contain a link to `A`, as the CID for `A` depends on the
CID of `B` itself. Hence the link structure on for `DAG-JSON` and its related variants is a directed
acyclic graph.


TODOs: 
* Write something about Merkle DAGs and the actual implementation.
* Write something about the Protobuf data format.

Some good references:

* https://ipld.io/docs/
  * Documentation for IPLD
* https://raw.githubusercontent.com/multiformats/multicodec/master/table.csv
  * The multicodecs supported by CID