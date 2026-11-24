# Functions and results in Epholang 0.3

Define functions at the top level with typed parameters. A function can call another user function that was declared earlier. Default arguments, direct recursion and indirect recursion are rejected.

Use `-> T` for a function returning a value. Every path must execute a typed `return T expression`. A function declared `-> none` still returns a value, such as `return none null`. Use `-|` for a procedure that finishes at the end of its body. It produces no value and rejects every form of `return`.

Consume a value through a declaration, assignment, argument, condition, return or another expression. If you only want its effects, write `_ = expression`. The right side executes once and any runtime error propagates. The discard creates no binding. A standalone literal, variable reference, arithmetic expression or value-returning call raises a static error.

```epholang
function Report() -> none:
	Output("Reported\n")
	return none null

function Finish() -|:
	Output("Done\n")

none result := Report()
Output("#{result}\n")
_ = Report()
Finish()
```

Here `Report()` produces `null` each time and writes a message. `Finish()` is already a complete statement, just like `Output(...)`.

See the [complete language reference](Syntax-Overview) for related syntax and diagnostic rules.
