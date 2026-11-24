# Introduction to Epholang 0.3

Epholang uses explicit types, source-order declarations and static checking. The checker validates the whole file before execution, including code inside branches and functions. A misspelled name, an unused declaration or a mismatched type is diagnosed before the interpreter executes the first statement. Errors that depend on runtime inputs, such as indexing beyond the end of a list, can still happen during execution.

An integer and a floating-point number are separate types. You can combine types with a union and inspect a variable's declared type separately from its current value. A function explicitly declares either a result type with an arrow or an effect-only body with the no-result marker. Every produced value must be consumed or explicitly discarded.

The interpreter ships with built-in modules for strings, mathematics and conversion. Programs load these at the beginning of a file under a local alias. The language has two loop forms, conditionals and first-class type values for the supplied type operations.

Start with [installation](Installation) and the [tutorial](Hello-World). For existing 0.2 code, read the [migration guide](Migration-to-0.3).
