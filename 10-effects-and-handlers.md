# 10. Defining effects and handlers

[Contents](README.md) | **English** | [日本語](ja/10-effects-and-handlers.md)

Chapter 6 used the effects and handlers of the standard library. This chapter shows how to declare your own: `effect` defines an interface of operations, `handler` and `dyn handler` implement them, capability values (`use E`) let you pass a specific handler explicitly without letting it outlive its `with`, handler members open scoped resources on demand, `layer` bundles handlers and handler members together, and labels tell two uses of one effect apart (`[effect]`).

## Declaring an effect and a handler

An `effect` lists the operations a caller can invoke (`[effect.decl]`). A handler implements every operation of one or more effects, and there are two ways to declare one: `handler` (`[effect.handler]`) and `dyn handler` (`[effect.dyn-handler]`):

```emel
import Std.Console.{Console, SystemConsole}

effect Logger {
  fn info(msg: String) -> ()
}

handler SilentLogger: Logger {
  fn info(_) {
    ()
  }
}

dyn handler PrefixLogger(prefix: String) -> Logger {
  with console = Console {
    provide {
      fn info(msg) {
        console.print_line("[#{prefix}] #{msg}")
      }
    }
  }
}

fn work(name: String) -> () uses { Logger } {
  log <- Logger
  log.info("started #{name}")
  log.info("finished #{name}")
}

fn main() {
  with SystemConsole, PrefixLogger(prefix: "app") {
    work("sync")
  }
  with SilentLogger {
    work("backup")
  }
}
```

```console
$ emela run
[app] started sync
[app] finished sync
```

- `handler SilentLogger: Logger` is a *static* handler. It has only operations: no parameters, nothing to prepare, and nothing to clean up. It fits a handler that answers from the arguments of the operation alone, or that calls external functions of its module, as `SystemConsole` does (chapter 17).
- `dyn handler PrefixLogger(prefix: String) -> Logger` is a *dynamic* handler. Its body is one block, which runs on entering the `with`. Everything outside `provide { ... }` is the *setup*; `provide` hands over the operations, and the body of the `with` runs at that point. The operations *capture* the parameters and the bindings of the setup, here `prefix` and `console`, as an anonymous function does (chapter 3). A `provide` can also have a `release` block, which chapter 11 covers.
- The types of the parameters of a `dyn handler` are written explicitly. Callers supply the arguments at the `with` as `PrefixLogger(prefix: "app")`, and they are evaluated outside the `with`, before any setup runs (`[effect.with]`).
- Parameter and return types of operations come from `effect Logger`. The handler omits the return type; each parameter is a pattern (just like a parameter of an anonymous function) and may carry an optional type annotation matching the effect declaration (`fn info(_)`, `fn info(msg: String)`). Even when an effect declares a `suspend fn` operation (chapter 13), the handler implements it with plain `fn` (writing `suspend fn` in a handler is a compile error, E4017). An operation that forwards directly to another function, method, or capability operation may also be written `fn name by e` (chapter 14).
- `PrefixLogger` uses `Console`. A handler does not write its requirements: the effects that its setup, its operations and its `release` use are its *requirements* (`requires(H)`), which must be provided where the handler is placed in a `with`. Because requirements stay on the handler, replacing `PrefixLogger` with another handler never changes the `uses` of `work`.
- An operation inside `provide` cannot use an effect *by name* from outside (E4301), because neither the declaration of the operation nor its caller mentions that effect. The setup binds it first, as `with console = Console { ... }` does (more on this item below). To call a function that uses the effect by name, provide the captured capability to that call: `with Console by console { show(msg) }`. Effects that a `with` inside the operation itself provides, the host effects, the host kinds, and the module's `External` need no binding.
- The same applies to a static `handler`. In 0.30, an operation of one that uses another effect by name still compiles, with a warning (W4003); 0.31 makes it an error.
- An operation in an `effect` may declare `fails E`. Its implementations may raise only errors within `E`, so replacing the handler never changes the caller's `E` either.
- A handler may implement several effects, as long as their operation names do not clash (`dyn handler SystemTx(conn: Connection) -> Query + Execute`, `handler Offline: Http + Clock`). Inside an operation body or `release`, `self` is the capability of the handler, and can be passed to a parameter of type `use Logger`; it does not exist yet in the setup (E2108).
- Both effects and handlers may take ordinary type parameters (`effect State[S]`, `dyn handler Memory[S](value: S) -> State[S]`). Every type parameter of a handler must appear in its effects or in the type of one of its parameters (E4013), and its type arguments are determined once at each `with` or `layer` site (`[effect.with]`).
- An item in a `with` or `layer` carries parentheses when something is made or run for it, even with no arguments (`[effect.with]`): a `dyn handler` (`AppLogger()`), a built-in handler (`Tasks()`, `Queue(...)`, `Generator(...)`), a `layer` (`Platform()`, `AppBase()`), and a `dyn handler` member (`Vault.Open(...)`) must have parentheses (E4108, or E4104 where an argument is missing). A static handler (`SystemConsole`, `SilentLogger`) must *not* have them (E4104).

An effect declared in source must have at least one operation or handler member. Only the built-in host effects `Async` (`[effect.host]`) and `Io` (`[effect.host-access]`) and the per-module `External` effect (`[effect.external]`) have none. A handler declared in a module removes that module's `External` from its setup, `release`, and operation bodies, but does *not* remove `Io` — every handler that calls into the host leaves `Io` in the `R` of its `with` (chapters 15 and 17). `ProcessHost` and `PageHost` are not effects at all: they are *host kinds* — requirements on what kind of host launches the program, with no operations or handlers (`[effect.host-kind]`).

> **Code written before 0.30.** Until 0.29, a handler with parameters was written as a `handler` with fields, an `init` block and `Self(...)`. That form still compiles in 0.30 with a warning (W4004) and is removed in 0.31. Chapter 11 ends with how to rewrite it.

## State and stateful handlers

Values in Emela never change, and neither do the bindings that a handler captures. When a handler needs mutable state, such as an in-memory store or a test handler that records calls, it uses the standard library's `State[S]` effect (`Std.State`, `[effect.state]`):

```emel
import Std.Map
import Std.Map.{Map}
import Std.State.{State}

effect Store {
  fn get(key: String) -> Option[String]
  fn put(key: String, value: String) -> ()
}

dyn handler MemoryStore(data: use State[Map[String, String]]) -> Store {
  provide {
    fn get(key) {
      Map.get(data.get(), key)
    }

    fn put(key, value) {
      data.update(|m| Map.insert(m, key, value))
    }
  }
}

fn register(id: String, name: String) -> Option[String] uses { Store } {
  store <- Store
  store.put(id, name)
  store.get(id)
}

fn main() {
  with data = State(Map.empty()) {
    found = with MemoryStore(data:) { register("u1", "Ada") }
    dbg(found)
    dbg(Map.to_list(data.get()))
    ()
  }
}
```

```console
$ emela run
Some("Ada")
[("u1", "Ada")]
```

- `State[S]` provides `get() -> S`, `set(value: S) -> ()`, and `update(f: fn(S) -> S) -> ()`. Because `f` in `update` is pure, `update` runs atomically even when tasks share the state (chapter 13).
- `with data = State(initial) { body }` opens a new state and binds `data` to it, with the type `use State[S]` (`[effect.state]`). The next section explains such bindings. The state ends when the `with` ends; if `body` fails with an error, the state is discarded and only the error propagates (to keep the state on failure, `escape` inside `body`).
- `MemoryStore` takes the state as a parameter, so the code that opens the handler can read the state afterwards. A handler that keeps its state to itself opens it in its own setup instead: `dyn handler MemoryStore() -> Store { with data = State(Map.empty()) { provide { ... } } }`.
- Two states are told apart by their names (`with hits = State(0), misses = State(0)`), even when they have the same type. To provide a state by name, declare a label for it (below).

> **`State` by name in 0.30.** The specification allows an effect with type parameters, such as `State[S]`, only through a capability or a label (`[effect.decl]`). Version 0.30 also accepts it by name: `with State(0) { ... }` provides `State[Int]`, and `st <- State[Int]` uses it. The test handlers of the standard library read their states that way in 0.30 (chapter 8), and will take them as arguments in a later version, which rejects the use by name. This book uses `State` by name only with those test handlers.

## Named `with` items and capability types `use E`

An unnamed item in a `with` provides its effect *by name*, so any code inside the block can obtain it through an effect alias (`log <- Logger`). When you need two instances of the same effect at once, or want to hand a specific handler to a function, bind the item with a name (`[effect.with]`, `[effect.use]`):

```emel
import Std.Console.{Console, SystemConsole}

effect Logger {
  fn info(msg: String) -> ()
}

dyn handler PrefixLogger(prefix: String) -> Logger {
  with console = Console {
    provide {
      fn info(msg) {
        console.print_line("[#{prefix}] #{msg}")
      }
    }
  }
}

fn mirror(primary: use Logger, secondary: use Logger, msg: String) -> () {
  primary.info(msg)
  secondary.info(msg)
}

fn main() {
  with SystemConsole {
    with app = PrefixLogger(prefix: "app"), audit = PrefixLogger(prefix: "audit") {
      mirror(app, audit, "user signed in")
    }
  }
}
```

```console
$ emela run
[app] user signed in
[audit] user signed in
```

- `app` and `audit` are *capabilities* (or *capability values*): values representing an open handler, with type `use Logger`. Operations are called on them directly (`primary.info(msg)`).
- As in chapter 6, a list of `with` items that does not fit on one line is enclosed in parentheses (`with (item1, item2, ...) { ... }`) and written with one item on each line and a trailing comma (`[effect.with]`, `[fmt.wrap]`).
- A named item provides nothing by name: `with app = PrefixLogger(...)` makes `app` available through that binding, and does not provide `Logger` to `log <- Logger` or to requirements of other items in the same `with`. A named item is never overridden by a later item either.
- A `layer` (below) cannot be bound as a named item (`with x = Platform()` does not compile).
- `log <- Logger` is an *effect alias*, not a value: it can appear only as `log.op(...)` or `log.op`, and as an argument of a call (below). Storing it, returning it, or binding it to another name does not compile (E4404).
- `use E` is a type and can appear in parameters, fields of a `type` or an `enum`, tuples, lists, and return types. A handler implementing several effects produces a value of type `use E1 + E2`, which can be passed where `use E1` is expected (narrowing to only the operations of `E1`). An unconstrained type parameter `[C]` accepts capability types directly; `use E` satisfies none of `Eq`, `Ord` and `Show`, so two capabilities cannot be compared with `==`.
- When a capability (or a value whose type contains one) is passed as an argument to a handler, that capability is recorded in `captures(H)` and stays in the `R` of the `with` that opens the handler (`[type.rules]`). Because `captures(H)` comes from outside the `with`, no item of the same `with` provides it, and the enclosing `with` still tracks its lifetime and whether it may suspend (chapters 14 and 15).

### Binding the provider of an effect

A function that uses an effect by name sometimes has to call one that takes a capability. A named item whose right side is an *effect* instead of a handler, `x = E`, binds the capability that already provides `E` by name (`[effect.with]`):

```emel
import Std.Console.{Console, SystemConsole}

effect Logger {
  fn info(msg: String) -> ()
}

dyn handler ConsoleLogger() -> Logger {
  with console = Console {
    provide {
      fn info(msg) {
        console.print_line(msg)
      }
    }
  }
}

fn audit(log: use Logger, msg: String) -> () {
  log.info("audit: #{msg}")
}

fn sign_in(user: String) -> () uses { Logger } {
  with log = Logger {
    log.info("#{user} signed in")
    audit(log, user)
  }
}

fn sign_out(user: String) -> () uses { Logger } {
  log <- Logger
  log.info("#{user} signed out")
  audit(log, user)
}

fn main() {
  with SystemConsole, ConsoleLogger() {
    sign_in("ada")
    sign_out("ada")
  }
}
```

```console
$ emela run
ada signed in
audit: ada
ada signed out
audit: ada
```

- `with log = Logger { ... }` opens no handler: it runs no setup and no `release`. It requires `Logger`, which is why `sign_in` still has `uses { Logger }`, and gives the handler that provides it the name `log` for the block.
- This is what the setup of `ConsoleLogger` does with `Console`: its operations capture `console`.
- `log` keeps referring to that handler even where a `with` inside the block provides `Logger` again.
- Like every named item, `x = E` provides nothing by name, and `x` cannot leave the `with`, even though the handler itself lives longer (E4405).
- An effect alias written as an argument is a short form of the same thing (`[effect.use]`). In `sign_out`, `audit(log, user)` means `with h = Logger { audit(h, user) }` with a fresh name `h`. The capability exists only for that call, so the result of the call cannot hold it (E4405), and the call is not a tail call (chapter 4). An alias cannot be passed to an item of a `with` this way (E4404); use `with log = Logger` around it.
- `State`, `Tasks`, `Queue`, `Semaphore` and `Generator` are each the name of both an effect and its built-in handler. In a named item, the parentheses tell them apart: `with sem = Semaphore(permits: 1)` opens a new semaphore, and `with sem = Semaphore` binds the one that is already provided. (The others have type parameters, so they are not provided by name.)
- A host effect cannot be bound (`with io = Io`, E4402), because no handler provides it.

## Handler members

Some effects act as a factory that opens scoped resources on demand: a database pool opening connections, a file system opening files, or a semaphore granting permits. An effect can declare a *handler member* for this (`[effect.decl]`, `[effect.dyn-handler]`):

```emel
import Std.Console.{Console, SystemConsole}

effect Vault {
  dyn handler Open(scope: String) -> Bucket
}

effect Bucket {
  fn write(entry: String) -> ()
}

dyn handler ConsoleVault() -> Vault {
  with console = Console {
    provide {
      dyn handler Open(scope) {
        console.print_line("open #{scope}")
        provide {
          fn write(entry) {
            console.print_line("#{scope}: #{entry}")
          }

          release {
            console.print_line("close #{scope}")
          }
        }
      }
    }
  }
}

fn main() {
  with SystemConsole, ConsoleVault() {
    with bucket = Vault.Open(scope: "orders") {
      bucket.write("created #1")
      bucket.write("paid #1")
    }
  }
}
```

```console
$ emela run
open orders
orders: created #1
orders: paid #1
close orders
```

- Every handler of `Vault` must implement `Open`. The implementation leaves out the effects after `->` and `fails`, and may leave out the types of the parameters, because the declaration in `effect Vault` gives them. Its body is a setup with its own `provide`.
- The implementation captures what the setup of the outer handler bound, here `console`, and follows the same rule as an operation: it cannot use an effect by name from outside (E4301), not even in its own setup. The effects that the outer handler binds are requirements of the outer handler (`ConsoleVault`).
- A handler member can be opened as a named `with` item (`with bucket = Vault.Open(...)` or, through a capability, `with bucket = vault.Open(...)`), as an unnamed `with` item (`with Vault.Open(...)`, which provides its effect by name), or inside a `layer` (below). Anywhere else it does not compile (E4106). Its `release` runs when that `with` ends.
- A handler member that may suspend when opened or released is declared `suspend dyn handler` (as `Semaphore.Permits` is in chapter 13). Without `suspend`, its setup and `release` cannot suspend (E4303).
- An effect can also declare a static member, `handler ReadOnly: ReadFiles`, for a handler that takes no parameters and has no setup. It is implemented as `handler ReadOnly { ... }` and opened without parentheses (`with files = Sandbox.ReadOnly`).

## Bundling handlers with `layer`

Real applications wire many handlers together, and handlers often depend on each other's effects. A `layer` bundles handlers, handler members, and other layers to be opened together in a `with` or in another `layer` (`[effect.layer]`):

```emel
import Std.Console.{Console, SystemConsole}

effect Config {
  fn app_name() -> String
}

effect Logger {
  fn info(msg: String) -> ()
}

dyn handler StaticConfig(name: String) -> Config {
  provide {
    fn app_name() {
      name
    }
  }
}

dyn handler AppLogger() -> Logger {
  cfg <- Config
  prefix = cfg.app_name()
  with console = Console {
    provide {
      fn info(msg) {
        console.print_line("[#{prefix}] #{msg}")
      }
    }
  }
}

layer AppLive(name: String) {
  AppLogger()
  StaticConfig(name:)
  SystemConsole
}

fn main() {
  with AppLive(name: "billing") {
    log <- Logger
    log.info("ready")
  }
  with AppLive(name: "billing"), StaticConfig(name: "staging") {
    log <- Logger
    log.info("ready")
  }
}
```

```console
$ emela run
[billing] ready
[staging] ready
```

- The order of items in a `layer` has no meaning. `AppLive` lists `AppLogger()` before `StaticConfig`, even though the setup of `AppLogger` uses `Config`. (A setup, unlike an operation, may use effects by name.) The compiler orders the setups from `requires(H)` and runs `release` in the reverse order (`[dyn.with]`, chapter 11).
- A `layer` may declare parameters with concrete types (`layer AppLive(name: String)`), including capability parameters (`use E`) or capability-bound types. Arguments are passed when the layer is opened in a `with` or in another `layer`, and are evaluated once outside the `with` before any setup runs. A layer without parameters is opened with empty parentheses (`AppBase()`, `Platform()`).
- An item in a `layer` may pass arguments (`StaticConfig(name:)`, `Vault.Open(scope: "orders")`), and those arguments must be pure expressions (empty `E` and `R`, so not even `Io`) because layer items have no evaluation order — they may reference the layer's parameters and combine them with pure functions. To pass a value computed with effects or errors, take it as a parameter of the layer (or list the handler separately in `with`).
- A `layer` may include handler member items, either by effect name (`Vault.Open(scope: "orders")`) or through a capability parameter of the layer (`vault.Open(scope: "orders")`), providing the member's effects by name. Named items (`x = ...`) cannot appear in a `layer`.
- Two items in a `layer` providing the same effect do not compile, and neither do cycles among layers or among handler requirements.
- A layer may leave some requirements unsatisfied to be provided by an outer `with`. Listing a handler after a layer in a `with` (`with AppLive(name: "billing"), StaticConfig(name: "staging")`) replaces only that handler; the setup of the overridden handler does not even run (`[effect.with]`).

## Labels and `X by S`

A named item tells two handlers of one effect apart by passing capabilities. When the two roles should instead be provided *by name*, reaching every function called inside the `with`, declare a *label*: an effect with the same operations as another one (`[effect.label]`):

```emel
import Std.Console.{Console, SystemConsole}

effect AuditLog of Console

dyn handler Prefixed(prefix: String) -> Console {
  with console = Console {
    provide {
      fn print_line(message) {
        console.print_line("#{prefix}#{message}")
      }

      fn print_error_line(message) {
        console.print_error_line("#{prefix}#{message}")
      }
    }
  }
}

fn greet(name: String) -> () uses { Console } {
  console <- Console
  console.print_line("Hello, #{name}!")
}

fn sign_in(name: String) -> () uses { AuditLog, Console } {
  audit <- AuditLog
  audit.print_line("sign in: #{name}")
  greet(name)
  with Console by AuditLog { greet("auditor") }
}

fn main() {
  with SystemConsole, AuditLog by Prefixed(prefix: "[audit] ") {
    sign_in("Ada")
  }
  with SystemConsole, AuditLog by Console {
    sign_in("Bob")
  }
}
```

```console
$ emela run
[audit] sign in: Ada
Hello, Ada!
[audit] Hello, auditor!
sign in: Bob
Hello, Bob!
Hello, auditor!
```

- `effect AuditLog of Console` declares the label `AuditLog`, with `Console` as its *underlying effect*. The operations are those of `Console`, but `R` tells the two apart, so the type of `sign_in` shows that it writes to an audit log as well as to the console.
- The item `X by S` provides the effect or label `X` by name, with the handler that the *source* `S` denotes. The source can be:
  - a handler or a handler member to open, as `Prefixed(prefix: "[audit] ")` (it is written as an item of a `with` is, and its setup and `release` run as usual);
  - another effect or label that is already provided: `AuditLog by Console` sends the audit log to the regular console, and `Console by AuditLog` makes the audit log serve code that knows only `Console`, such as `greet`;
  - a capability: with `log: use Console`, `with Console by log { greet("Ada") }` turns a capability back into a provider by name. It is the counterpart of `log = Console`.
- `X by S` provides only `X`, even when the handler implements other effects too. It cannot be bound to a name (`x = AuditLog by ...`), and cannot be listed in a `layer`.
- The other items of the same `with` can satisfy what the source requires. `Prefixed` itself requires `Console`, which `SystemConsole` provides here.
- A label that nothing provides is an error like any other effect (E4301). It never falls back to the underlying effect by itself, so an audit log cannot end up in the regular output unnoticed.
- A label is not a handler's effect or a capability's type: a handler implements `Console`, not `AuditLog` (E4003), and a parameter is written `use Console` (E2106). `with audit = AuditLog` binds the capability that provides `AuditLog`, with the type `use Console`.
- The underlying effect is an effect declared in Emela, with its type arguments written out: `effect Hits of State[Int]` gives a state a name of its own, provided with `with Hits by State(0)`. It cannot be a label, a host effect, or a built-in effect such as `Tasks` (E4201).

## Why capabilities cannot leak

A capability is valid only while the `with` that opened its handler is active; once that `with` ends, the handler's `release` has run and its resource is gone. The type system therefore forbids any capability (directly, inside a data structure, or captured in a closure) from leaving the `with` that made it (`[effect.escape]`):

```emel
import Std.Console.{Console, SystemConsole}

effect Logger {
  fn info(msg: String) -> ()
}

dyn handler ConsoleLogger() -> Logger {
  with console = Console {
    provide {
      fn info(msg) {
        console.print_line(msg)
      }
    }
  }
}

fn make_greeter() {
  with log = ConsoleLogger() {
    || log.info("hi")
  }
}
```

```console
$ emela check
error[E4405]: capability `log` leaves the `with` that made it
    ╭─[ src/main.emel:19:5 ]
    │
 18 │   with log = ConsoleLogger() {
    │              ──────┬──────
    │                    ╰──────── made here; it ends with this `with`
 19 │     || log.info("hi")
    │     ────────┬────────
    │             ╰──────────
────╯

1 error
```

The closure `|| log.info("hi")` captures `log`, so its `R` contains the capability `log`. Returning it from `with log = ConsoleLogger()` would let someone call `log.info("hi")` after `ConsoleLogger` has already ended. Passing that closure to `List.each` *inside* the `with` is fine, because it never leaves the scope.

An error is not a way out either: the type of a field of an `error` cannot hold a capability, so `error Broken(log: use Logger)` does not compile (E4411, `[error.decl]`). To hand a capability back within its `with`, return it as an ordinary value.

An effect alias (`log <- Logger`) behaves differently: it is not a capability of any particular `with`. A closure that calls `log.info("hi")` has `Logger` (the effect name) in its `R`, so it may be returned freely and will use whatever `Logger` handler is active where it is eventually called.

## Summary

- `effect` declares operations (optionally with `fails`, never `uses`) and optional handler members. A static `handler Name: Effect` implements them when there is nothing to prepare; a `dyn handler Name(params) -> Effect` runs a setup and hands over the operations with `provide`. Operations are implemented with plain `fn` (even for `suspend fn` operations).
- Operations capture the parameters and bindings of the setup, and do not use effects by name from outside: the setup binds them with `with x = E`. The requirements of a handler are inferred, and handlers that reach the host leave `Io` in `R`.
- Items in `with` or `layer` that run or open something take parentheses (`AppLogger()`, `Platform()`, `Vault.Open(...)`); static handlers (`SystemConsole`, `SilentLogger`) do not.
- Mutable state lives in `State[S]`, opened with `with st = State(initial)` and passed as a capability to the handlers that use it.
- A named `with` item (`with x = H`) binds a capability value of type `use E` and does not provide `E` by name. `with x = E` binds the capability that already provides `E`, and an effect alias written as an argument does the same for one call. Capabilities can be passed to functions, narrowed (`use E1 + E2` to `use E1`), opened via handler members (`x = E.M(...)`), and passed to a handler as arguments (entering `captures(H)` in the `R` of its `with`).
- `layer` bundles handlers, handler members, and other layers, and may take parameters (including `use E` capabilities). The order of the setups follows item requirements, and a later item in a `with` overrides a handler from a layer.
- A label (`effect L of E`) gives a second role of an effect its own name in `R`. `X by S` provides an effect or a label by name from a handler, from another effect or label, or from a capability.
- A capability cannot escape the `with` that created it, whether directly, in a data structure, or captured by a closure, and an error cannot hold one.

Chapter 11 examines the full lifecycle of handlers: how the setup and `release` guarantee deterministic resource cleanup in every outcome.

---

[← 9. Traits](09-traits.md) | [Contents](README.md) | [11. The lifetime of resources →](11-resources.md)
