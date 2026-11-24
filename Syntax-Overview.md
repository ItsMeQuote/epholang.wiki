# Epholang 0.3 syntax


| Feature     | Example / rule                                                           |
| ----------- | ------------------------------------------------------------------------ |
| Numbers     | `int` (`i64`) and `flt` (`f64`); no implicit mixing                      |
| Other types | `str`, `bool`, `none`, and type values (`type`)                          |
| Lists       | `ls<int>`, `ls<flt>`, `ls<str>`, `ls<bool>`, `ls<none>` — one level deep |
| Variables   | `int age := 20` and `age = 21`                                           |
| Functions   | `function Square(int x) -> int:`                        |
| Conditions  | `if …: / else if …: / else:`                          |
| Loops       | `loop condition:` or `loop item in items:`                         |
| Strings     | `Output("Hello, #{name}!\n")`                                            |
| Comments    | `/* block comments /* can nest */ */`                                    |

**Blocks** start on the line after a header ending in `:`. Use one tab per nesting level. Blank lines and comment-only lines do not set a level. Code after the closing delimiter of a multiline comment on the same line inherits the indentation from the comment’s opening line. Use tabs on continuation lines inside calls, indexes and lists. EphoFMT preserves multiline lists and adds a trailing comma after their last element.

**Strings** support nested interpolation, such as `"Result: #{strings:Repeat("Hi #{name}", 2)}"`. Keep each interpolation on one physical line. Escapes such as `\n` and `\"` are still available in string text.

**Functions** are declared at the top level before use. Each parameter has an explicit type. Default arguments and recursion are forbidden. In a function declared with `-> T`, every path must return a value with a typed `return T expression`. The marker `-|` is valid only in a function header. Such a function finishes at the end of its body and forbids every form of `return`.

```epholang
function Display(str message) -|:
	Output(message)

function Find() -> none:
	return none null

Display("Ready\n")
none result := Find()
Output(result)
_ = Find()
```

Here `Find()` returns the value `null` of type `none`. You can store, print, or explicitly discard it. `Display()` and `Output()` produce no value. Call them as statements. Assigning their result, passing it as an argument, or writing `_ = Display("Ready")` is a static error.

**Using results.** Every expression that produces a value must use it in context. For example, standalone `42`, `result`, and `Length("abc") + 1` are errors. Use `_ = expression` to evaluate an expression once for its effects and discard its value. Errors propagate normally. A single `_` is valid only on the left of this statement. It creates no binding. Both `_ := value` and `result = _` are errors. Epholang has no operation to delete declarations through `_`. Names such as `_item` follow the ordinary identifier rules.

**Union types** use `|`. For example, `int | str` allows an integer or a string and `ls<int | str>` allows both types as list elements.

**Lists** start at index **1** and require an `int` index. `Insert` and `Remove` return new lists.

**Input and output** do not add a newline automatically. Use `\n` explicitly.

**Arithmetic** distinguishes `int` and `flt`. An `int / int` expression returns `flt` only when its mathematical quotient is exactly representable in binary64 (`5 / 2` works; `1 / 3` raises a runtime error). Integer overflow is an error, and mixed numeric operations require explicit conversion.


[Syntax in 0.2](Syntax-Overview-0.2)
