Domain specific languages allow you to write code in ways more optimized to specialized tasks. These can often be thought of as interpreters for programming languages other than the one the interpreter is written in, and you may already be familiar with a few, such as template engines, or testing frameworks.

Marrow DSL takes a simpler approach: treating the code fundamentally as lines of input text which trigger transformations instead of implementing a complete lexer, parser, then abstract syntax tree (AST) representation and code generation.  This results in a basic DSL framework less than a quarter the size of an average template engine.

**Note:** Lexing, parsing, and AST functionality _is_ provided by Python itself and can be used to accomplish the needs of a transformer, if absolutely required.

Another significant difference between Marrow DSL and other DSL engines is that transformation is seamless at module import time, and the bytecode resulting (as managed by Python itself) may have no dependency at all on the Marrow DSL engine that produced it, allowing Marrow DSL (and engine implemented using it) to be a build time, and not production deployment dependency.

## Summary

A Marrow DSL boils down to two things: DSL metadata registration and processing customization, represented as a class registered via `entry_points` under the `marrow.dsl` namespace, and; one or more transformation classes registered under the `entry_points` namespace for your named DSL which are used to inspect, claim, and transform lines of input.

The mechanism by which transformation is triggered may be somewhat alien: Python unicode decoding hooks for source files, executed when opening the source file, prior to parsing, compilation, byte code storage, and evaluation during import. To control this magic requires use of _encoding declaration_.


### Naming of Encodings

DSLs may have flags and simple options associated with them. Due to limitations on the way Python searches for encoding prefixes on source files, the names available are restricted.

* Within the general name for a specific DSL, any alphanumeric characters (`a-z`, `0-9`, regardless of case) may be used. This name is parsed early and used to look up the appropriate named metadata `entry_point` from the `marrow.dsl` namespace. E.g.: `cinje`

* Allowed flags must be declared via `FLAGS` DSL metadata and are enabled within individual encoding declarations as suffixes on the name, each prefixed with a period. Multiple may be concatenated. E.g. the `raw` and `unsafe` flags on the `cinje` encoding: `cinje.raw.unsafe`

* Canonical ordering of flags is lexicographically sorted.

* Flags conform to the same naming restrictions as DSL names, additionally allowing hyphens if so declared.

* Options are identified as hyphen-separated key value pairs. These are kept unambiguous from flags containing hyphens by the explicit declaration of allowed flags in the DSL metadata. Allowed options are defined through assignment of `__slots__` explicitly naming options to allocate storage for.

* Restrictions on options are as per flags. Though values may contain multiple hyphens, the key can not contain any. Numeric-seeming values will be cast to integers automatically during encoding declaration parsing.


##### TODO

* bnf syntax


## Metadata



* 


## Transformation

Transformation is a stack-based, almost coroutine-like streaming process utilizing Python's `yield` syntax extensively. Individual transformers cooperate to construct the working context as they go, with block transformers manipulating whole lines, and inline transformers manipulating substrings of a line. Additionally, block transformers may be unbuffered, where they may generate one or more lines in response to a line, or buffered, where they act as context managers helping to subdivide the source text into logical sections by constructing "nested" (though not really) buffers.

Two fundamental classes power the transformation process:

* `Line` defines the content, context, and metadata for a line of source input or transformed output. This includes such Python metadata as scope (denoted by indentation in the output), buffer membership, classification, or source line number.

* `Lines` represents a contextual buffer. Initially there are two: one representing the entirety of the source input, the other representing the translated output generated so far. As mentioned in the transformation summary, block transformers may construct additional buffers to collect multiple lines while waiting for an exit condition (e.g. capturing function contents by entering on a `def` declaration, exiting on a reduction in scope). As such, `Lines` also tracks the stack of context managers operating upon it.

Individual DSLs may override the specific `Line` and `Lines` implementations in use to further specialize behaviour.


### Logical Lines

* common metadata
* extended metadata
* origin tracing
* continuation


### Buffers

* common metadata
* context stack
* reentrant FIFO, push to head mid-iteration


## Transformers


### Block Transformers

* unbuffered
* buffered


### Inline Transformers

* delimited interpolation


### AST Transformers

* buffer context exit triggered
* post other transformation on the buffer contents


## Notes

* In accordance with [PEP 3120](https://www.python.org/dev/peps/pep-3120/), the default encoding of the underlying textual content of all pre-transformation DSLs is UTF-8.
  * Transformers should only operate on native unicode text unless additional processing, such as AST analysis, is absolutely required for the operation of the transformer. The standard library includes a vast amount of introspection, parsing, compilation, and other tools prior to needing to process and regenerate the whole source file from an abstraction.
  * Any DSL whose purpose is the generation of text should similarly default to UTF-8 output.