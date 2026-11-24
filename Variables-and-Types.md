# Variables and types in 0.3

Declare a variable with `int count := 1`. Assign a new value with `count = 2`. Use the variable, for example with `Output(count)`. Types include int, flt, str, bool, none and one-level lists. A union such as `int | str` accepts either member. Lists and strings use one-based indexing. A lone underscore is reserved for explicit discard.

Import `types` and use `types:DeclaredTypeOf(variable)` for the declared type or `types:CurrentTypeOf(expression)` for the current type of a value.

[Full syntax](Syntax-Overview) · [0.2 reference](Variables-and-Types-0.2)
