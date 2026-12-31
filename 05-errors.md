# 5. Errors

[Contents](README.md) | **English** | [日本語](ja/05-errors.md)

Some operations cannot always produce their result: a user may not exist, a string may not be a number. Emela calls such an outcome an *error*. An error is part of what a function promises: it appears in the function's type, the compiler checks that every caller deals with it, and the code that deals with it is written apart from the code that computes the result.

A mistake in the program itself, such as dividing by zero, is not an error in this sense. It is a *defect*, which no type mentions and which stops the program. This chapter covers both, and how to tell which one a situation calls for.

`fail` raises an error, and `escape` handles one. Between the two, nothing needs to be written: an error that a function does not handle goes on to its caller.

## Declaring an error

An error is declared with `error`, in the same form as a type:

```emel
error NotFound(id: Int) derive Show

error Banned(name: String) derive Show

type User(id: Int, name: String, banned: Bool)

const USERS = [User(id: 1, name: "Ada", banned: False), User(id: 2, name: "Bob", banned: True)]

fn find_user(id: Int) -> User fails NotFound {
  USERS |> List.find(|u| u.id == id) |> Option.or_fail(NotFound(id:))
}

fn active_user(id: Int) -> User fails NotFound | Banned {
  user = find_user(id)
  if user.banned { fail Banned(name: user.name) }
  user
}
```

- `error NotFound(id: Int)` declares a type and a constructor, as a `type` does. `NotFound(id: 1)` is a value that can be bound, passed and stored like any other.
- An error can also have no fields: `error Unauthorized`.
- An error is told apart from other errors by its name, its *tag*. `NotFound(id: 1)` and `NotFound(id: 2)` are the same error with different contents.
- `derive Show` lets the error be shown, which matters when it reaches `main` (below).

### Raising an error

`fail` ends the computation with an error. In `active_user`, `fail Banned(name: user.name)` ends the function, and the caller receives the error in place of a result.

The type of `fail ...` is `Never`, the type with no values from chapter 1: the expression never produces a value, so it fits anywhere a value of any type is expected. That is why `if user.banned { fail ... }` needs no `else`, and why `fail` can stand in one branch of an `if` that produces a value in the other.

`Option.or_fail(opt, err)` is the bridge from an `Option`: it returns the contents of `Some`, or fails with `err` on `None`.

### The errors of a function

A function's errors are part of its type. `find_user` is written `-> User fails NotFound`: it returns a `User`, or fails with `NotFound`. The errors are a set of tags separated by `|`, as in `fails NotFound | Banned`; their order does not matter.

`active_user` calls `find_user` and does nothing about `NotFound`. The error goes on to the caller of `active_user` by itself, and `NotFound` is in the `fails` of `active_user` too. There is no operator to write at the call: every call can pass an error on.

The signature decides how strictly the errors are checked (`[error.fails]`):

| Written | Meaning |
|---|---|
| No result type | The errors are inferred, together with the result type |
| `-> T` | The function does not fail. An error it does not handle is a compile error |
| `-> T fails A \| B` | The function fails with exactly these errors |

So writing `-> User` for `active_user`, without its `fails`, does not compile:

```console
$ emela check
error[E3201]: unhandled error `NotFound`
    ╭─[ src/main.emel:14:10 ]
    │
 14 │   user = find_user(id)
    │          ──────┬──────
    │                ╰────────
────╯
   = help: handle it with `escape`, or declare it with `fails`

error[E3201]: unhandled error `Banned`
    ╭─[ src/main.emel:15:20 ]
    │
 15 │   if user.banned { fail Banned(name: user.name) }
    │                    ──────────────┬─────────────
    │                                  ╰───────────────
────╯
   = help: handle it with `escape`, or declare it with `fails`

2 errors
```

For each error that the signature does not allow, the compiler points at the first expression that raises it.

## Handling an error

`escape` handles the errors of the expression before it. It is written after the expression, with arms, in the same form as `match`. The following functions use the declarations above:

```emel
error Forbidden(reason: String) derive Show

fn describe(id: Int) -> String {
  active_user(id).name escape {
    NotFound(_)   -> "nobody"
    Banned(name:) -> "#{name} (banned)"
  }
}

fn name_or_guest(id: Int) -> String fails Banned {
  active_user(id).name escape {
    NotFound(_) -> "guest"
  }
}

fn checked_name(id: Int) -> String fails NotFound | Forbidden {
  active_user(id).name escape {
    Banned(name:) -> fail Forbidden(reason: "#{name} is banned")
  }
}

fn main() {
  dbg(describe(1))
  dbg(describe(2))
  dbg(describe(3))
  dbg(name_or_guest(3))
  dbg(checked_name(1))
  refused = checked_name(2) escape {
    _ -> "refused"
  }
  dbg(refused)
  ()
}
```

```console
$ emela run
"Ada"
"Bob (banned)"
"nobody"
"guest"
"Ada"
"refused"
```

When the expression gives a value, the value goes through and the arms are not used. When it fails, the arm for the error gives the value instead. Each function shows one way to use this.

- `describe` recovers from every error. The arms handle both `NotFound` and `Banned`, so `describe` does not fail, and its signature `-> String` says so.
- `name_or_guest` handles only `NotFound`. An `escape` does not have to handle every error: the others go on to the caller, and `Banned` stays in its `fails`.
- `checked_name` turns one error into another. An arm can `fail` too, and its error is added to the errors of the function.
- `_` handles every error. It is for when the error itself does not matter, as for `refused`.

An arm of an `escape` matches an error by its constructor, with patterns for its fields, or with `_`. It cannot bind the error to a variable: the errors handled by one `escape` can be of different types, and no type holds "one of `NotFound` or `Banned`". An arm whose pattern matches only some values of an error, such as `NotFound(id: 1)`, handles those values; the error stays among the errors of the function, because the other values still go on. An arm for an error that the expression cannot raise gets a warning (W3201).

An arm gives a value of the same type as the expression, or fails. So to keep the error as information, change the value first: `Some(find_user(id)) escape { NotFound(_) -> None }` turns the error into an `Option`.

### Errors from functions passed as arguments

A function that takes a function passes the errors of that function on (chapter 3):

```emel
error Negative(n: Int) derive Show

fn check(n: Int) -> Int fails Negative {
  if n < 0 { fail Negative(n:) }
  n
}

fn main() {
  dbg(List.map([1, 2], check))
  fixed = List.map([1, -2, 3], check) escape {
    Negative(n:) -> [n]
  }
  dbg(fixed)
  ()
}
```

```console
$ emela run
[1, 2]
[-2]
```

`List.map(xs, check)` fails with `Negative` when `check` does, and stops at that element. A function that accepts only functions that do not fail says so in the parameter's type, `f: fn(Int) -> Int fails {}`; passing `check` to it does not compile.

## Option or error

Both an `Option` and an error say that there may be no result. The standard library chooses between them in a way that works for your own functions too (`[lib.api-rules]`):

- When looking something up may find nothing, or a position may be out of range, return an `Option`: `List.get`, `List.find`. A missing result is an ordinary answer, and the caller usually decides what to do next on the spot.
- When the input is malformed, fail with an error: `Int.parse(s)` fails with `ParseError`. The caller rarely has a sensible value to use in place of the result.
- When something outside the program goes wrong, such as a file that cannot be read, the operation of the effect fails with an error (chapter 6).
- When the caller has broken a rule that it was required to keep, it is a defect.

Converting is short in both directions: `Option.or_fail(opt, err)` from an `Option` to an error, and `Some(f(x)) escape { _ -> None }` from an error to an `Option`.

### Converting in place

Two postfix operators convert without naming a function (`[error.escape]`). `!` takes the value out of an `Option` or a `Result`, and turns its absence into an error. `?` does the reverse: it turns an error of the expression before it into a value.

```emel
fn sum_first_two(xs: List[Int]) -> Option[Int] {
  (List.get(xs, 0)! + List.get(xs, 1)!)?
}

fn parse_port(text: String) -> Result[Int, ParseError] {
  Int.parse(text)?ParseError?
}

fn double(port: Result[Int, ParseError]) -> Int fails ParseError {
  port! * 2
}

fn main() {
  dbg(sum_first_two([3, 4, 5]))
  dbg(sum_first_two([3]))
  dbg(parse_port("8080"))
  dbg(parse_port("http"))
  dbg(Result.or(parse_port("http"), 80))
  dbg(double(parse_port("8080")))
  dbg(List.get([3], 1)!)
  ()
}
```

```console
$ emela run
Some(7)
None
Ok(8080)
Err(ParseError(input: "http"))
80
16160
error: Missing
```

| Written | When there is a value | When there is none |
|---|---|---|
| `opt!`, for an `Option` | The contents of `Some` | Fails with `Option.Missing` |
| `res!`, for a `Result` | The contents of `Ok` | Fails with the error in `Err` |
| `expr?` | `Some(value)` | `None`, when `expr` fails with `Option.Missing` |
| `expr?T?` | `Ok(value)` | `Err(e)`, when `expr` fails with the error `T` |

- `Option.Missing` is an error without fields. A function that lets it pass has `Option.Missing` in its errors, as any other error. It does not say what was missing, so `emela lint` warns when a public function fails with it (W3203); `Option.or_fail` gives the failure a name of its own.
- `?` handles only `Option.Missing`, and `?T?` handles only the error `T`. The other errors of the expression go on to the caller. `?` on an expression that cannot fail with `Option.Missing` does not compile (E3205).
- `Result[A, E]` is an `enum` with the variants `Ok(A)` and `Err(E)` (`[api.result]`). It is for keeping an outcome as a value, such as in a list or in a field, together with its error. A function that can fail says so with `fails` and does not return a `Result`; the standard library does the same (`[lib.api-rules]`).
- The module `Result` has the functions `ok` and `err`, which give an `Option`, `or`, which gives a default for `Err`, and `is_ok` and `is_err`.
- The operators bind more tightly than the operators written before a value or between values: `-x!` is `-(x!)`, and `a! + b!` adds two contents. Two `?` cannot be written next to each other (E1118); write a space or parentheses between them.

> **Experimental (`ensure`).** When `ensure` is enabled (chapter 2), `ensure Some(x) = opt instead { fail ... }` unpacks an `Option`, or checks a guard, and fails early.

## Errors and tail calls

A call of a function to itself takes no stack when it is in tail position (chapter 4). In an `escape`, the two parts differ (`[fn.loop]`):

- The body of an arm is in tail position when the `escape` is, because nothing is left to do after the arm.
- The expression that the `escape` handles is not in tail position, because an arm may still run after it.

So to try again after an error, write the next attempt in an arm:

```emel
error Refused(port: Int)

fn connect(port: Int) -> String fails Refused {
  if port < 8003 { fail Refused(port:) }
  "connected to port #{port}"
}

fn connect_from(first: Int) -> String {
  loop go(port: first) {
    connect(port) escape {
      Refused(_) -> go(port + 1)
    }
  }
}

fn main() {
  dbg(connect_from(8000))
  ()
}
```

```console
$ emela run
"connected to port 8003"
```

`connect_from` tries one port after another, and takes the same stack however many it tries. The other way around, a call to `go` inside the expression that an `escape` handles, does not compile (E3111). An `escape` around the whole `loop` expression is fine.

A function that calls itself by its own name is not held to this rule, and a call in the expression of an `escape` can look like a tail call. `emela lint` (chapter 7) warns about it (W3102):

```emel
error Closed

fn poll(n: Int) -> Int fails Closed {
  if n > 2 { fail Closed }
  poll(n + 1) escape {
    Closed -> n
  }
}
```

```console
$ emela lint
warning[W3102]: self call to `poll` is not guaranteed to run in constant stack space
   ╭─[ src/main.emel:5:3 ]
   │
 5 │ ╭─▶   poll(n + 1) escape {
   │ │     ─────┬─────
   │ │          ╰───────
   ┆ ┆
 7 │ ├─▶   }
   │ │
   │ ╰───────── the arms of this `escape` can run after it
───╯
   = help: write the `escape` outside the recursion, or bind the result of the call to a name if the recursion is not meant as a loop

1 warning
```

When each call really is meant to have its own `escape`, bind the result to a name first (such as `rest = poll(n + 1) escape { ... }`, then `rest`). That says so, and silences the warning.

The operand of a postfix `!` or `?` is not in tail position either, because the operator does its work after the call.

## When an error reaches main

An error that no function handles reaches `main`, and the program ends:

```emel
error NotFound(id: Int) derive Show

fn find(id: Int) -> String fails NotFound {
  if id == 1 { "Ada" } else { fail NotFound(id:) }
}

fn main() {
  dbg(find(1))
  dbg(find(9))
  ()
}
```

```console
$ emela run
"Ada"
error: NotFound(id: 9)
$ echo $?
1
```

The line `error: ...` goes to standard error, and the exit code is 1. The error is shown with its `Show`; an error without `Show` is shown by its name alone, as `error: NotFound`.

## Defects

A defect is a mistake that the program cannot be expected to recover from. It does not appear in any type, and `escape` does not handle it.

```emel
fn average(xs: List[Int]) -> Int {
  List.fold(xs, from: 0, f: |sum, x| sum + x) / List.length(xs)
}

fn main() {
  dbg(average([1, 2, 3]))
  dbg(average([]))
  ()
}
```

```console
$ emela run
2
defect: division by zero
$ echo $?
101
```

Defects come from:

- `panic(message)`, for a situation the code has ruled out, and `todo()`, for code not written yet;
- dividing an integer by zero, and a few other operations whose input is outside what they accept, such as converting `NaN` to an `Int`;
- a failed `assert` in a test (chapter 8);
- exhaustion: tasks or generators that wait for each other with nothing able to wake them (`deadlock`, chapter 13);
- an exception thrown by a function of the host (chapter 17).

When a defect reaches the top of the program, it writes `defect: ...` to standard error and exits with code 101, so that it can be told apart from an error (1). Before it does, the clean-up of the resources the program holds still runs (chapter 11).

To turn an error into a defect, `panic` in an arm: `load_config(path) escape { _ -> panic("the bundled config must load") }`. A defect cannot be turned back into an error inside ordinary code. It is observed only at a boundary: the top of the program, the test runner, or `Exit.attempt` (chapter 13).

`average([])` fails because the code divides by the length without asking whether the list is empty. Whether that should be a defect or an error is a decision about `average`: if an empty list is a mistake of the caller, the defect is right; if it is an input to expect, `average` should check it and return an `Option` or fail with an error of its own.

## Summary

- An error is declared with `error`, raised with `fail`, and handled with `escape`. An error that is not handled goes on to the caller without anything written at the call.
- A function's errors are in its type, as `fails A | B`. A function that writes its result type and no `fails` does not fail.
- `escape` can handle all the errors of an expression, some of them, or turn them into other errors or into values.
- An error is told apart from others by its tag. Arms match tags, or `_`.
- Postfix `!` turns `None` or `Err(e)` into an error, and `?` or `?T?` turns an error back into an `Option` or a `Result`.
- An arm of an `escape` in tail position is in tail position; the expression that the `escape` handles is not, and neither is the operand of a postfix `!` or `?`.
- Use an `Option` for a result that may be absent, an error for input that may be wrong, and a defect for a mistake in the program.
- An error that reaches `main` ends the program with exit code 1; a defect ends it with 101.

Chapter 6 is about the other thing in a function's type besides its errors: the effects it uses.

---

[← 4. Repetition without changing values](04-repetition.md) | [Contents](README.md) | [6. Using effects →](06-using-effects.md)
