A Marrow DSL boils down to two things: DSL metadata registration and processing customization, represented as a class registered via `entry_points` under the `marrow.dsl` namespace, and; one or more transformation classes registered under the `entry_points` namespace for your named DSL which are used to inspect, claim, and transform lines of input.


## Metadata

* 


## Transformation

Transformation is a stack-based, almost coroutine-like streaming process utilizing Python's `yield` syntax extensively. Individual transformers cooperate to construct the working context as they go, with block transformers manipulating whole lines, and inline transformers manipulating substrings of a line. Additionally, block transformers may be unbuffered, where they may generate one or more lines in response to a line, or buffered, where they act as context managers helping to subdivide the source text into logical sections by constructing "nested" (though not really) buffers.


### Lines

Two fundamental classes power the transformation process:

* `Line` defines the content, context, and metadata for a line of source input or transformed output. This includes such Python metadata as scope (denoted by indentation in the output), buffer membership, classification, or source line number.

* `Lines` represents a contextual buffer. Initially there are two: one representing the entirety of the source input, the other representing the translated output generated so far. As mentioned in the transformation summary, block transformers may construct additional buffers to collect multiple lines while waiting for an exit condition (e.g. capturing function contents by entering on a `def` declaration, exiting on a reduction in scope). As such, `Lines` also tracks the stack of context managers operating upon it.


### Lines

* common metadata
* extended metadata
* origin tracing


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