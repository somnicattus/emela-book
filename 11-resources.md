# 11. The lifetime of resources

[Contents](README.md) | **English** | [日本語](ja/11-resources.md)

Memory in Emela is managed automatically, and when a value's memory is freed is unspecified (`[dyn.memory]`). External resources such as database connections, open files, network sockets, and semaphore permits cannot wait for memory to be reclaimed: they must be acquired at a clear point and released promptly, even when something fails.

Emela ties resource lifetimes to `with`, not to values. There are no destructors attached to data types. Instead, a resource is a `dyn handler` whose setup acquires it on entering `with` and whose `release` cleans it up on leaving `with` (`[effect.dyn-handler]`, `[dyn.with]`).

## Setup, `provide` and `release`

Chapter 10 showed that the body of a `dyn handler` runs on entering the `with`, up to its `provide`. A `provide` can also contain one `release` block, which runs on leaving it:

```emel
import Std.Console.{Console, SystemConsole}

error Broken

effect Session {
  fn query(sql: String) -> String fails Broken
}

dyn handler FakeSession(name: String) -> Session {
  with console = Console {
    console.print_line("open #{name}")
    provide {
      fn query(sql) {
        console.print_line("#{name}: #{sql}")
        if sql == "BAD" { fail Broken }
        "ok"
      }

      release {
        console.print_line("release #{name}")
      }
    }
  }
}

fn main() {
  with SystemConsole {
    res = with FakeSession(name: "s1") {
      s <- Session
      s.query("SELECT 1")
    }
    console <- Console
    console.print_line("result: #{res}")

    recovered = with FakeSession(name: "s2") {
      s <- Session
      s.query("BAD")
    } escape {
      Broken -> "recovered"
    }
    console.print_line("result: #{recovered}")
  }
}
```

```console
$ emela run
open s1
s1: SELECT 1
release s1
result: ok
open s2
s2: BAD
release s2
result: recovered
```

In the second block, `s.query("BAD")` fails with `Broken`, and `FakeSession`'s `release` runs *before* `escape` outside the `with` catches the error.

The body of a `dyn handler` reads from top to bottom in the order it runs: the setup, then the body of the `with` at the `provide`, then the `release` block, and then the `release`s of the `with`s around the `provide`, from the inside out. The operations and `release` capture what the setup bound, so the resource is an ordinary local binding, visible only inside the handler. The pairing between the setup and `release` is structural:

- A handler can be used only through a `with` that opens it, so there is no way to skip its setup or its `release`.
- A capability cannot leave the `with` that created it (chapter 10), so no code can touch the resource after `release` has run.
- `release` runs once on leaving the `with`, however the body ends: normal value, `fail`, defect (`panic` or failed `assert`), or interruption (chapters 12 and 13).
- A handler implementing several effects (`dyn handler H(...) -> A + B`) runs its setup once and its `release` once.

### Every path reaches a `provide`

A setup can branch, and each branch of an `if` or a `match` may have a `provide` of its own, with different operations and a different `release`:

```emel
import Std.Console.{Console, SystemConsole}

error NoSpace(needed: Int) derive Show

effect Cache {
  fn describe() -> String
}

dyn handler SizedCache(size: Int) -> Cache {
  if size > 1000 { fail NoSpace(needed: size) }
  if size == 0 {
    provide {
      fn describe() {
        "disabled"
      }
    }
  } else {
    with console = Console {
      provide {
        fn describe() {
          "#{size} entries"
        }

        release {
          console.print_line("freed #{size} entries")
        }
      }
    }
  }
}

fn describe(size: Int) -> String fails NoSpace uses { Console, Io } {
  with cache = SizedCache(size:) { cache.describe() }
}

fn main() {
  with SystemConsole {
    console <- Console
    console.print_line(describe(0))
    console.print_line(describe(10))
    console.print_line(describe(5000))
  }
}
```

```console
$ emela run
disabled
freed 10 entries
10 entries
error: NoSpace(needed: 5000)
$ echo $?
1
```

- Every path through the setup ends with a `provide { ... }` or with an expression of type `Never`, such as `fail` or `panic`. Anything else does not compile (E4019), and neither does a `provide` anywhere but at the end of a path (E4018).
- When the setup ends without reaching a `provide`, as it does for `5000`, the body of the `with` does not run, and no `release` block runs.
- The errors of the setup are errors of the `with` that opens the handler. They are inferred, or declared after the effects (`-> Cache fails NoSpace`). On a `pub dyn handler`, `emela lint` asks for the declaration (W3003).

### `release` cannot fail

The error set `E` of `release` must be empty (E4007). Leaving a `with` may already be unwinding an error or defect, so cleanup cannot introduce a typed error of its own:

```emel
error CloseFailed

effect File {
  fn read() -> String
}

fn close_raw() -> () fails CloseFailed {
  fail CloseFailed
}

dyn handler RawFile() -> File {
  provide {
    fn read() {
      "data"
    }

    release {
      close_raw()
    }
  }
}
```

```console
$ emela check
error[E4007]: `release` of handler `RawFile` cannot fail, but this may fail with error `CloseFailed`
    ╭─[ src/main.emel:18:7 ]
    │
 18 │       close_raw()
    │       ─────┬─────
    │            ╰───────
────╯
   = help: handle it with `escape`, or turn it into a defect with `panic`

1 error
```

If cleanup calls something that can fail, handle the error inside `release` with `escape` (for example, logging it and continuing), or turn it into a defect with `panic`. The return value of `release` is discarded, so its type does not matter. Unlike a `fn` operation, `release` is allowed to call `suspend fn` operations (chapter 13) and is not interrupted while it runs, though it must not use a capability of `Yield` (E4016, chapter 12).

## Order of setup and release

A `with` with several items (`with H1, ..., Hn { body }`) runs in four steps (`[dyn.with]`):

1. Evaluate the arguments of `H(arguments)` and parameterized layers `L(arguments)` from left to right outside the `with`, before any setup runs (for a parameterized layer, its arguments are evaluated once when at least one expanded item is not overridden, and then the pure argument expressions of its items are evaluated). Effects provided by items of this `with` are not in scope for the arguments. If an unnamed item is overridden by a later item for the same effect, its arguments are still type-checked but are not evaluated, and its setup never runs (`[effect.with]`).
2. Sort the items by their requirements and run each setup once. Any unnamed item whose effect satisfies `requires(H)` of another item in the same `with` is opened first, keeping the written order where requirements do not constrain it (named items provide nothing by name, so they do not satisfy requirements, and capabilities passed via `captures(H)` come from outside the `with` and do not affect the order). A handler member item (`E.M(...)` or `c.M(...)`, with or without `x =`, or inside a `layer`) is ordered only by `E` or `c`, not by the requirements of the member's implementation. An item that binds an effect (`x = E`) or provides one from another effect or label (`X by Y`, chapter 10) comes after the item that provides that effect; it has no setup of its own, and nothing to release.
3. Evaluate the body.
4. Run the `release`s in the reverse order of the setups, then return the outcome of the body (value, error, defect, or interruption).

Because `release` runs in reverse order, a handler's `release` can safely use any effect from `requires(H)`: the handlers that provide those effects are still active and will be released only afterward.

```emel
import Std.Console.{Console, SystemConsole}

error ConnectFailed derive Show

effect Config {
  fn dsn() -> String
}

effect Db {
  fn ping() -> String
}

dyn handler EnvConfig() -> Config {
  with console = Console {
    console.print_line("open Config")
    provide {
      fn dsn() {
        "db://local"
      }

      release {
        console.print_line("release Config")
      }
    }
  }
}

dyn handler LiveDb(should_fail: Bool) -> Db fails ConnectFailed {
  cfg <- Config
  url = cfg.dsn()
  with console = Console {
    console.print_line("open Db (#{url})")
    if should_fail { fail ConnectFailed }
    provide {
      fn ping() {
        "pong from #{url}"
      }

      release {
        console.print_line("release Db (#{url})")
      }
    }
  }
}

fn main() {
  with SystemConsole {
    console <- Console
    console.print_line("--- success ---")
    with LiveDb(should_fail: False), EnvConfig() {
      db <- Db
      console.print_line(db.ping())
    }
    console.print_line("--- setup fails ---")
    with LiveDb(should_fail: True), EnvConfig() {
      db <- Db
      console.print_line(db.ping())
    } escape {
      ConnectFailed -> console.print_line("caught ConnectFailed")
    }
  }
}
```

```console
$ emela run
--- success ---
open Config
open Db (db://local)
pong from db://local
release Db (db://local)
release Config
--- setup fails ---
open Config
open Db (db://local)
release Config
caught ConnectFailed
```

Even though `LiveDb` is written before `EnvConfig`, `LiveDb` requires `Config`, so `EnvConfig` is opened first and released last.

## Failures during the setup and `release`

A `release` block runs if and only if the setup reached its `provide` (`[dyn.with]`):

- If evaluating an argument of `H(args)` fails, no setup has run yet, so nothing is released and the `with` ends with that error.
- If a setup fails (as `LiveDb(should_fail: True)` did above), the body is skipped, `LiveDb`'s `release` block does *not* run because its `provide` was not reached, and everything already opened is released in reverse order: first what the failed setup itself had opened with a `with`, then the other handlers of the same `with` (`EnvConfig`).

Defects inside `release` follow a fixed precedence so that no cleanup is skipped (`[dyn.defect]`):

- If the body ended with a normal value, an error, or an interruption, a defect in `release` becomes the result of the `with`.
- If the body already ended with a defect, or if the `with` is closing its contents because of exhaustion (chapter 13), that first defect stays the result, and each defect from a `release` is appended as a note (`note: the release of handler <name> also failed: <message>`).
- In every case, all remaining handlers still run their `release`.

## Opening resources in the setup

A handler often needs a resource of its own for as long as it is open, such as a repository handler leasing a connection from a `Pool`. Its setup opens the resource with a `with` around the `provide`, and the operations capture the capability:

```emel
import Std.Console.{Console, SystemConsole}

effect Pool {
  dyn handler Lease(id: Int) -> Conn
}

effect Conn {
  fn exec(cmd: String) -> ()
}

effect Repo {
  fn save(item: String) -> ()
}

dyn handler PrintPool() -> Pool {
  with console = Console {
    provide {
      dyn handler Lease(id) {
        console.print_line("lease ##{id} acquired")
        provide {
          fn exec(cmd) {
            console.print_line("conn ##{id}: #{cmd}")
          }

          release {
            console.print_line("lease ##{id} returned")
          }
        }
      }
    }
  }
}

dyn handler PooledRepo() -> Repo {
  scoped with conn = Pool.Lease(id: 1), console = Console
  console.print_line("repo ready")
  provide {
    fn save(item) {
      conn.exec("INSERT #{item}")
    }

    release {
      console.print_line("repo closing")
    }
  }
}

fn main() {
  with SystemConsole, PrintPool() {
    with PooledRepo() {
      repo <- Repo
      repo.save("book")
    }
  }
}
```

```console
$ emela run
lease #1 acquired
repo ready
conn #1: INSERT book
repo closing
lease #1 returned
```

`scoped with` (chapter 6) makes the rest of the setup the body of the `with`, so the `provide` is inside it without another level of braces.

- `PooledRepo`'s `release` runs *first*, while `conn` is still open, and then the `with` around the `provide` ends and returns the lease. The nesting of the source is the order of the release.
- Calling `conn.exec(...)` in an operation does not add `Conn` to `requires(PooledRepo)`; `PooledRepo` requires only `Pool` and `Console`, which its setup uses.
- If the setup fails after opening the lease, the lease is returned as the error passes the `with`.
- A resource opened by a `with` that ends *before* the `provide` is released at the end of that `with`, and the operations cannot capture it (E4405).

## When `release` does not run

`release` runs on every normal exit, typed error, defect, and interruption. The specification lists the only three situations where a `release` may not run or may be cut off (`[dyn.with]`):

- When the program cannot obtain the memory it needs, whether releases run is implementation-defined (`[dyn.memory]`).
- When a `release` waits inside an exhausted `with` (`[dyn.suspend]`, chapter 13): if all code inside that `with` waits again for something made by that `with` or a `with` inside it, the waiting `release`s are cut off there, and `Exit.attempt` does not observe it. The `release` of `Tasks`, `Task.Background`, or `Generator` is not cut off: it closes the code it waits for and waits for it to unwind.
- When the process itself ends abruptly (via an OS signal such as Ctrl-C, an external function calling `abort`, or calling an `@export` function while a launch is already running on the same thread, chapter 17), no further Emela code runs.

In all other cases, entering a `with` and leaving it are strictly balanced.

## Rewriting a handler from before 0.30

Until 0.29, a handler with a lifetime was a `handler` with *fields*, an `init` block that built the handler value with `Self(...)`, and a `release` block that read the fields through `self`. The start of `FakeSession` was written like this:

```emel
handler FakeSession(name: String): Session {
  init(name: String) {
    Self(name:)
  }

  release {
    console <- Console
    console.print_line("release #{self.name}")
  }

  fn query(sql) {
    console <- Console
    console.print_line("#{self.name}: #{sql}")
    "ok"
  }
}
```

Version 0.30 accepts this form with warnings, and 0.31 removes it (`[effect.handler]`):

| Before | Now | Warning in 0.30 |
|---|---|---|
| `handler H(field: A): E` with `init(param: B)` | `dyn handler H(param: B) -> E`, whose setup is the old `init` | W4004 |
| `Self(field: value)` at the end of `init` | `field = value`, then `provide { ... }` | W4004 |
| `self.field` in an operation or in `release` | The captured binding `field` | W4004 |
| `console <- Console` in an operation | `with console = Console { ... }` around the `provide` | W4003 |
| `handler Open(path: String): File` in an `effect` | `dyn handler Open(path: String) -> File` | W4004 |
| `conn = Pool.Lease(...)` in an `init` | `with conn = Pool.Lease(...) { ... }` around the `provide` | W4005 |
| `handler H(): E` without an `init` or a `release` | `handler H: E`, opened as `H` | W4004 |

Nothing changes where the handler is opened with arguments, or for the functions that use its effect.

## Summary

- Resources are managed by `dyn handler`s scoped to `with`, not by destructors on values: the setup acquires, `provide` hands over the operations, and `release` cleans up.
- `release` runs once for every handler whose setup reached its `provide`, whether the body returns normally, fails, dies with a defect, or is interrupted.
- Every path through a setup ends in a `provide` or in an expression of type `Never`.
- `release` must have an empty error set `E`, may call suspending operations (except `Yield`), and is not interrupted while running.
- Within one `with`, arguments evaluate left to right outside the `with`, setups run in requirement order, and releases run in the reverse order.
- A setup can open other resources with a `with` around its `provide`; they are released *after* the owning handler's `release`.
- Defects in `release` never skip remaining releases; when the body already died with a defect (or the `with` is closing due to exhaustion), release defects are recorded as notes.

Chapter 12 builds on handlers and `release` to introduce pull-based suspension with generators and `for`.

---

[← 10. Defining effects and handlers](10-effects-and-handlers.md) | [Contents](README.md) | [12. Generators and `for` →](12-generators.md)
