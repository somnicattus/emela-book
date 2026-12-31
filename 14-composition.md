# 14. Designing with composition

[Contents](README.md) | **English** | [日本語](ja/14-composition.md)

Emela has no classes, no inheritance, and no run-time dynamic dispatch. Larger programs are built by composing three small mechanisms that Part I and Part II have already introduced: `opaque` types to guard invariants, traits to abstract over data types, and effects with handlers to abstract over behavior and resources.

This chapter compares when to use each tool and shows the main pattern for layering behavior: a handler that delegates to a capability it captures.

## Hiding representation with `opaque`

Whenever a type carries a rule that its values must satisfy (an email address contains `@`, a money amount is not negative, a list stays sorted), make it `pub opaque` in its own module (chapter 7).

`src/money.emel`:

```emel
pub error NegativeAmount(cents: Int) derive Show

pub opaque type Money(cents: Int) derive Eq, Ord

pub fn from_cents(cents: Int) -> Money fails NegativeAmount {
  if cents < 0 { fail NegativeAmount(cents:) }
  Money(cents:)
}

pub fn add(a: Money, b: Money) -> Money {
  Money(cents: a.cents + b.cents)
}

impl Money: Show {
  fn show(self) {
    rest = self.cents % 100
    pad = if rest < 10 { "0" } else { "" }
    "$#{self.cents / 100}.#{pad}#{rest}"
  }
}
```

`src/main.emel`:

```emel
import Money

fn main() {
  price = Money.from_cents(1250)
  tax = Money.from_cents(125)
  total = price.add(tax)
  dbg("#{total}")
  ()
}
```

```console
$ emela run
"$13.75"
```

- Outside `Money`, values can be constructed only through `Money.from_cents` and `Money.add`, so a `Money` anywhere in the program is guaranteed to be non-negative.
- Callers cannot read `cents` or match on `Money(...)`, so the module can change its representation later (for example to `Int64`) without breaking callers.
- `Decode` and `ObjectKey` cannot be derived for an `opaque` type (chapter 9), because a derived decoder would construct values without running `from_cents`.
- Notice that `Money` writes `impl Money: Show` by hand instead of deriving `Show`: a derived `Show` would print `Money(cents: 1375)` and reveal the hidden field.

`opaque` solves data integrity and representation hiding. It does not choose between different implementations at run time.

## Traits as interfaces over data

Use a `trait` when an operation depends only on the type of a value and has one canonical meaning per type: equality (`Eq`), ordering (`Ord`), formatting (`Show`), serialization (`Encode`, `Decode`, `Shaped`), or domain conversions such as `FromText` in chapter 9.

- Coherence guarantees a single `impl Type: Trait` in the whole program (`[trait.impl]`). You never have to pass an implementation around or worry that two modules picked different orderings for the same type.
- Every call resolves to its `impl` at compile time, with no run-time indirection.
- Trait functions are pure by default (`[trait.effects]`). They do not hold open connections, read the clock, or swap behavior between production and tests.

If a single type seems to need two different `impl`s of the same trait (one for production and one for tests, or one writing to a file and one to memory), the interface belongs in an `effect`, not a `trait`.

## Effects as interfaces over behavior

Use an `effect` when an interface describes what a component does to the world and callers should remain independent of how it is done:

```emel
import Std.Console.{Console, SystemConsole}
import Std.Map
import Std.Map.{Map}
import Std.State.{State}

error DuplicateUser(id: String) derive Show

type Account(id: String, name: String)

effect Accounts {
  fn find(id: String) -> Option[Account]
  fn save(account: Account) -> ()
}

effect Notifier {
  fn send(to: String, message: String) -> ()
}

fn sign_up(id: String, name: String) -> Account fails DuplicateUser uses { Accounts, Notifier } {
  accounts <- Accounts
  notifier <- Notifier
  accounts.find(id) match {
    Some(_) -> fail DuplicateUser(id:)
    None -> {
      account = Account(id:, name:)
      accounts.save(account)
      notifier.send(id, "Welcome, #{name}!")
      account
    }
  }
}

dyn handler InMemoryAccounts() -> Accounts {
  with accounts = State(Map.empty()) {
    provide {
      fn find(id) {
        Map.get(accounts.get(), id)
      }

      fn save(account) {
        accounts.update(|m| Map.insert(m, account.id, account))
      }
    }
  }
}

dyn handler ConsoleNotifier() -> Notifier {
  with console = Console {
    provide {
      fn send(to, message) {
        console.print_line("notify #{to}: #{message}")
      }
    }
  }
}

layer App {
  InMemoryAccounts()
  ConsoleNotifier()
  SystemConsole
}

fn main() {
  account = with App() { sign_up("u1", "Ada") }
  dbg(account)
  ()
}
```

```console
$ emela run
notify u1: Welcome, Ada!
Account(id: "u1", name: "Ada")
```

- `sign_up` does not know whether `Accounts` talks to a SQL database or an in-memory `Map`, or whether `Notifier` sends email or prints to the console.
- `sign_up` takes no handler arguments or configuration records; its signature lists only the effects it needs (`uses { Accounts, Notifier }`), and wiring happens at the boundary (`layer App`, a parameterized `layer AppLive(db_url: String)` that passes configuration or capabilities to its handlers and handler members, or a test `layer` under `test/`).
- What each handler needs stays hidden from `sign_up`: `InMemoryAccounts` opens a `State` of its own in its setup, and the requirement of `ConsoleNotifier` (`Console`) surfaces only where the handler is placed in a `with`.

Keeping each effect focused on one role (`Accounts` separate from `Notifier`) lets every function's `uses` list show precisely what it can touch, and lets tests replace one handler without touching the rest. When two roles share the same operations — such as an audit log and a regular console — declare a label for the second role (`effect AuditLog of Console`) rather than reusing one effect for two meanings. The type of a function then says which role it uses, any handler of `Console` can serve either, and the wiring is decided at the boundary with `X by S` (`with SystemConsole, AuditLog by FileLog`, or `AuditLog by Console` to merge them; chapter 10). Declare a separate `effect` instead when the operations of the two roles should be able to change apart from each other.

## Delegating to a captured capability

Sometimes a handler wraps another implementation of the *same* effect: adding caching, counting reads, logging calls, or retrying requests. Such a handler takes the implementation that it wraps as a capability (`use Store`), and its operations capture it (`[effect.use]`, `[effect.dyn-handler]`):

```emel
import Std.Map
import Std.Map.{Map}
import Std.State.{State}

effect Store {
  fn get(key: String) -> Option[String]
  fn put(key: String, value: String) -> ()
}

dyn handler MemoryStore() -> Store {
  with data = State(Map.empty()) {
    provide {
      fn get(key) {
        Map.get(data.get(), key)
      }

      fn put(key, value) {
        data.update(|m| Map.insert(m, key, value))
      }
    }
  }
}

dyn handler CountingStore(inner: use Store, reads: use State[Int]) -> Store {
  provide {
    fn get(key) {
      reads.update(|n| n + 1)
      inner.get(key)
    }

    fn put by inner.put
  }
}

fn load_pair(a: String, b: String) -> (Option[String], Option[String]) uses { Store } {
  store <- Store
  (store.get(a), store.get(b))
}

fn main() {
  with raw = MemoryStore(), reads = State(0) {
    result = with CountingStore(inner: raw, reads:) {
      store <- Store
      store.put("x", "1")
      load_pair("x", "y")
    }
    dbg(result)
    dbg(reads.get())
    ()
  }
}
```

```console
$ emela run
(Some("1"), None)
2
```

- `fn put by inner.put` delegates `put` directly to the operation `inner.put` without repeating the parameters or the body (`[effect.handler]`). The same `fn name by e` shorthand works for `suspend fn` operations as well (still written `fn`, never `suspend fn`, chapter 10) and for functions in an `impl` (`fn encode by self.inner.encode`, chapter 9), forwarding to a capability operation, a method reference, or a function value.
- Calling `inner.get(key)` or delegating with `by inner.put` does *not* add `Store` to `requires(CountingStore)`. Instead, because `raw` is an argument of `CountingStore`, `raw` enters `captures(CountingStore)` and remains in the `R` of `with CountingStore(inner: raw, reads:)` (`[type.rules]`). The compiler therefore knows that `raw` belongs to an enclosing `with` that outlives `CountingStore`, and still tracks whether `raw` may suspend (or whether `R` is `Pure`) at the `with`.
- `raw` is a named item, so it provides nothing by name; `CountingStore` is the only unnamed provider of `Store` inside its body, so `load_pair` is guaranteed to go through the counter. Several wrappers can be stacked (`with a = MemoryStore() { with b = CachingStore(inner: a) { with CountingStore(inner: b, reads:) { ... } } }`) without ambiguity.
- To wrap a `Store` that the caller already provides by name, bind it first: `with inner = Store { with CountingStore(inner:, reads:) { ... } }` (chapter 10). The function around it then has `Store` in its `uses`, and only the code inside goes through the counter.

A handler that owns a sub-resource for its lifetime (like `PooledRepo` leasing a connection in chapter 11) opens the handler member in its setup instead of taking a capability. Calling operations on `conn` again adds no requirement, and the sub-resource is released after the `release` of the handler.

## Choosing the right tool

| Need | Tool |
|---|---|
| Protect a value's invariants or hide its fields | `pub opaque type` / `pub opaque enum` |
| One canonical operation per data type, checked statically | `trait` and `impl` |
| Swappable behavior, I/O, or test handlers | `effect` and `handler` or `dyn handler`, wired with `layer` and `with` |
| Two roles with the same operations, wired by name | Label (`effect L of E`), provided with `L by S` |
| Two instances passed explicitly, or wrapping one handler around another | Named `with` item + capability parameter (`use E`) |
| Scoped resource acquired and released deterministically | `dyn handler` with a `release`, at the top level or as a handler member |

## Summary

- `opaque` types enforce invariants at module boundaries and keep representations free to change.
- Traits abstract over data types with one globally coherent, statically resolved `impl` per `(Type, Trait)`.
- Effects and handlers abstract over behavior and environment; `layer` wires them together at the edge of the program, leaving business logic dependent only on the effects it names.
- A handler can wrap another handler of the same effect by taking a parameter `inner: use E` that its operations capture. The argument is recorded in `captures(H)` of its `with`, without adding `E` to `requires(H)`.

Chapter 15 steps back and surveys the whole type and effect system: the exact set of bugs that Emela's types rule out before a program runs.

---

[← 13. Suspension and structured concurrency](13-concurrency.md) | [Contents](README.md) | [15. What the types rule out →](15-what-types-rule-out.md)
