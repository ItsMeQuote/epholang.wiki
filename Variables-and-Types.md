# Values and declarations in Epholang 0.3

| Type | Example | Purpose |
| --- | --- | --- |
| `int` | `42` | Signed 64-bit integer |
| `flt` | `2.5` | Finite 64-bit floating-point number |
| `str` | `"Epholang"` | Unicode text |
| `bool` | `true` | Boolean |
| `none` | `null` | The null value |
| `ls<T>` | `list<int>{1, 2}` | One-level list |
| `type` | `int` in an expression | A type value used by introspection and conversion |

Put the declared type before the name. Use `:=` for initialization and `=` for later assignment. A union such as `int | str` accepts any of its members. The declared type stays the same when the current value changes. `type` values can be passed to the built-in type operations and printed directly.

```epholang
import "types" as types

int | str item := 42
Output("#{types:DeclaredTypeOf(item)} / #{types:CurrentTypeOf(item)}\n")
item = "answer"
Output("#{types:DeclaredTypeOf(item)} / #{types:CurrentTypeOf(item)}\n")
```

Expected output

```text
int | str / int
int | str / str
```

See the [complete language reference](Syntax-Overview) for related syntax and diagnostic rules.
