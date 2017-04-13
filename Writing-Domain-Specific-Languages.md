## Notes

* A Marrow DSL boils down to two things: DSL metadata registration and processing customization, represented as a class registered via `entry_points` under the `marrow.dsl` namespace, and; one or more transformation classes registered under the `entry_points` namespace for your named DSL which are used to inspect, claim, and transform lines of input.
* In accordance with [PEP 3120](https://www.python.org/dev/peps/pep-3120/), the default encoding of the underlying textual content of all pre-transformation DSLs is UTF-8.
  * Transformers should only operate on native unicode text unless additional processing, such as AST analysis, is absolutely required for the operation of the transformer. The standard library includes a vast amount of introspection, parsing, compilation, and other tools prior to needing to process and regenerate the whole source file from an abstraction.
  * Any DSL whose purpose is the generation of text should similarly default to UTF-8 output.