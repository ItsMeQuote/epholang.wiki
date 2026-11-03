This guide walks you through writing and running your first Epholang program.

You will create a source file, write a simple output statement, and execute it using the Epholang interpreter.

## 1. Create a Source File

Create a new file named `hello.epho`.

The `.epho` extension is used for Epholang source files.

## 2. Write Your First Program

Open `hello.epho` in your preferred text editor and add the following code:

```epholang
output("Hello, World!\n")
```

That's it. This is a complete Epholang program.

## 3. Understanding the Code

Let's break down the statement:

- `output` is a built-in function that writes a value to the output.
- `(` and `)` enclose the function argument.
- `"Hello, World!\n"` is a string.
  - `\n` represents a newline character.

One important detail: `output()` does not automatically append a newline. If you want the next output to appear on a new line, include `\n` explicitly.

## 4. Run the Program

Open a terminal in the directory containing `hello.epho`.

Execute:

```shell
epholang run hello.epho
```

The `run` command performs static checking and executes the program if no static errors are found.

Expected output:

```text
Hello, World!
```

## 5. What Happens When You Run It?

When Epholang executes a program, it performs several stages:

1. The source file is read and processed.
2. The code is parsed.
3. Static checking is performed before execution.
4. If static checking succeeds, the interpreter executes the program.

If static errors are detected, they are reported before the program starts executing.

## 6. Try Changing the Program

You can experiment with multiple output statements:

```epholang
output("Hello!\n")
output("Welcome to Epholang.\n")
output("This is my first program.\n")
```

Expected output:

```text
Hello!
Welcome to Epholang.
This is my first program.
```

Notice that each call explicitly includes `\n`.

## 7. Explore More Examples

The repository contains additional example programs:

- [Functions](https://github.com/ItsMeQuote/epholang/blob/main/examples/functions.epho)
- [Lists](https://github.com/ItsMeQuote/epholang/blob/main/examples/lists.epho)
- [Loops](https://github.com/ItsMeQuote/epholang/blob/main/examples/loops.epho)

You can also explore the other CLI commands:

```shell
epholang check hello.epho
epholang tokens hello.epho
epholang parse hello.epho
```

- `check` performs static checking without executing the program.
- `tokens` displays the lexer output.
- `parse` displays the parsed syntax tree.

For more information, see [[CLI Reference]].

## Next Steps

Now that you have successfully run your first Epholang program, continue with:

- [[Language Overview]]
- [[Variables and Types]]
- [[Functions]]