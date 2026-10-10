# Call an operation that can fail

Declare a recoverable operation once with `Result<T,E>`. An ordinary call gives
the value `T`; on failure, it triggers a `panic`. Add `try` when you want to
receive the `Result` and decide how to handle the error.

```sx
enum ParseError { invalid(str) }

func parse(text:str) Result<int,ParseError> {
    if text.count() == 0 {
        return Result<int,ParseError>.failure(ParseError.invalid("empty"))
    }
    return Result<int,ParseError>.success(42)
}

func main() {
    let answer = parse("42")
    print(answer)

    let result = try parse("")
    match result {
        success(value) => { print(value) }
        failure(error) => {
            match error { invalid(reason) => { print(reason) } }
        }
    }
}
```

This program prints `42`, then `empty`. Both calls use the same function.
No `try_` prefix or second implementation is needed. The expected type around
the call does not choose its mode: a `Result<int,ParseError>` variable must
receive `try parse(...)`, rather than `parse(...)`.

## Keep an error as a value

`try parse(text)` produces `Result<int,ParseError>`: `success(int)` or
`failure(ParseError)`. Capturing does not automatically return the error
from the enclosing function. It does not catch `panic` in the function body,
receiver, or arguments.

In this fragment, `argument()` uses an ordinary call; only `parse(...)` is
captured:

```sx
let result = try parse(argument())
```

The function, receiver, arguments, and defaults are evaluated once.
Free functions, methods, and callbacks follow the same rule. A function
reference keeps its declared `Result<T,E>` signature.

A function returning `T` directly uses an ordinary call. Applying `try` to an
expression that does not provide a `Result` is a compile error. A capture written
alone as a statement must be used, even with `Result<void,E>`; inspect it with
`match` or store it in a variable. An ordinary call to a `Result<void,E>`
operation is a statement with no value: it continues on `success()` and panics
on `failure(error)`.

## Handle or return the error explicitly

`try … else` extracts the success and runs a branch on failure. That branch
must leave the current flow. In this fragment, `load` explicitly returns
the same error:

```sx
func load(text:str) Result<int,ParseError> {
    let value = try parse(text) else error {
        return Result<int,ParseError>.failure(error)
    }
    return Result<int,ParseError>.success(value + 1)
}
```

Bind `error` when you use the original value. Write `else { ... }` to ignore it
intentionally. Every path in the block must exit with `return`, `break`,
`continue`, or another guaranteed termination; the block never provides a
replacement value.

To forward the `Result` without inspecting its contents, write
`return try parse(text)` from a function with the same return contract.

At a command boundary, this short form replaces the error with a `str`
message and returns it from the enclosing function:

```sx
func load_for_cli(text:str) Result<int,str> {
    let value = try parse(text) else error "cannot parse: $(text)"
    return Result<int,str>.success(value)
}
```

The message is evaluated once on failure and never on success.
The original error is unavailable in this form.

## Transform the error type

This fragment preserves the parsing result, then the transformation result:

```sx
enum AppError { input(ParseError) }

func convert(error:ParseError) AppError { return AppError.input(error) }

let config = try map_error(try parse(text), convert)
```

`map_error` calls the named transformation exactly once on failure and never
on success. As with any recoverable call, its ordinary call produces the success
or panics; `try map_error(...)` preserves the new Result.

## Keep Result constructions and data

`Result<int,ParseError>.success(42)` and `.failure(error)` construct Result
values. An existing Result variable remains data when read, passed to a
function, or returned.

An ordinary call extracts one layer: a `Result<Result<int,E>,F>` operation
produces a `Result<int,E>`. A `Result<T?,E>` return produces `T?`. A direct
`Result<T,E>?` return stays optional; `try` does not unwrap the optional to
look for a Result inside it.

Optional access to a recoverable method follows the same choice:
`source?.read()` produces `T?`, and `try source?.read()` produces
`Result<T,E>?`. When the receiver is absent, the method is not called.

A fatal failure displays the original error and call site. It does not promise
the scope cleanup that a normal termination with `return` would perform.

[Back to functions](README.md) ·
[Choose with an enum and `match`](../Data-types/Enums.md)
