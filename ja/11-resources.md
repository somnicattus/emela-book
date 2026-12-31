# 11. リソースのライフタイム

[目次](README.md) | [English](../11-resources.md) | **日本語**

Emela ではメモリは自動的に管理され、値のメモリがいつ解放されるかは規定されていません（`[dyn.memory]`）。一方で、データベース接続、開いたファイル、ネットワークソケット、セマフォの許可といった外部リソースは、メモリ回収を待つわけにはいきません。明確な時点で取得し、何かが失敗した場合も含めて速やかに解放する必要があります。

Emela はリソースのライフタイムを値ではなく `with` に結び付けます。データ型に紐づくデストラクタはありません。代わりにリソースは `dyn handler` として表現され、`with` に入るときにセットアップがリソースを取得し、`with` を出るときに `release` が後始末を行います（`[effect.dyn-handler]`、`[dyn.with]`）。

## セットアップ、`provide`、`release`

第 10 章で見たとおり、`dyn handler` の本体は、`with` に入るときに `provide` のところまで実行されます。`provide` には `release` ブロックを 1 つ書くことができ、これは `with` を出るときに実行されます。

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

2 つ目のブロックでは `s.query("BAD")` が `Broken` で失敗し、`with` の外側にある `escape` がエラーを捕捉する*前*に `FakeSession` の `release` が実行されています。

`dyn handler` の本体は、実行される順に上から下へ読めます。まずセットアップ、次に `provide` の位置で `with` の本体、続いて `release` ブロック、最後に `provide` を囲む `with` の `release` が内側から順に実行されます。操作と `release` はセットアップの束縛をキャプチャするため、リソースはハンドラの中だけで見える普通のローカル束縛です。セットアップと `release` の対応関係は構造的に保証されます。

- ハンドラを使うには、それを開く `with` を通るしかないため、セットアップや `release` を飛ばす方法はありません。
- ケイパビリティは自分を作った `with` の外へ出られないため（第 10 章）、`release` が実行された後にリソースへ触れるコードは書けません。
- 本体がどのように終わっても――正常な値、`fail`、欠陥（`panic` や失敗した `assert`）、割り込み（第 12 章、第 13 章）――`with` を抜けるときに `release` は 1 回実行されます。
- 複数のエフェクトを実装するハンドラ（`dyn handler H(...) -> A + B`）は、セットアップを 1 回、`release` を 1 回だけ実行します。

### どの経路も `provide` に到達する

セットアップは分岐できます。`if` や `match` の分岐ごとに、操作も `release` も異なる `provide` を書くことができます。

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

- セットアップのどの経路も、`provide { ... }` か、`fail` や `panic` のような `Never` 型の式で終わらなければなりません。それ以外で終わるとコンパイルできず（E4019）、経路の終わり以外の場所に `provide` を書いてもコンパイルできません（E4018）。
- `5000` の場合のように、`provide` に到達せずにセットアップが終わると、`with` の本体は実行されず、`release` ブロックも実行されません。
- セットアップのエラーは、ハンドラを開く `with` のエラーになります。エラーは推論されますが、エフェクトの後ろに宣言することもできます（`-> Cache fails NoSpace`）。`pub dyn handler` に宣言がない場合は、`emela lint` が指摘します（W3003）。

### `release` は失敗できない

`release` のエラー集合 `E` は空でなければなりません（E4007）。`with` を抜ける時点ですでに別のエラーや欠陥をアンワインドしている可能性があるため、後始末が独自の型付きエラーを持ち込むことはできません。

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

後始末の中で失敗し得る処理を呼ぶ場合は、`release` の中で `escape` を使ってエラーを処理する（たとえばログを出して続行する）か、`panic` で欠陥に変えます。`release` の戻り値は捨てられるため、型は何でも構いません。通常の `fn` 操作とは異なり、`release` は `suspend fn` 操作を呼び出すことができ（第 13 章）、実行中に割り込まれることもありません。ただし、`Yield` のケイパビリティは使えません（E4016、第 12 章）。

## セットアップと解放の順序

複数の項目を持つ `with`（`with H1, ..., Hn { body }`）は 4 つのステップで実行されます（`[dyn.with]`）。

1. どのセットアップも実行される前に、`H(arguments)` およびパラメータ付きレイヤ `L(arguments)` の引数を `with` の外側で左から右へ評価します（パラメータ付きレイヤでは、展開された項目のうち少なくとも 1 つが上書きされていないときに引数が一度だけ評価され、その後でレイヤ内項目の純粋な引数式が評価されます）。この `with` の項目が提供するエフェクトは引数のスコープには入りません。無名項目が同じエフェクトを提供する後ろの項目によって上書きされる場合、その引数は型検査こそされますが評価はされず、セットアップも実行されません（`[effect.with]`）。
2. 項目を要件に従って並べ替え、各セットアップを 1 回ずつ実行します。同じ `with` 内の別項目の `requires(H)` を満たす無名項目が先に開かれ、要件による制約がない部分では記述順が保たれます（名前付き項目は名前による提供を行わないため要件を満たさず、`captures(H)` を通じて渡されたケイパビリティも `with` の外側から来るため順序には影響しません）。ハンドラメンバ項目（`E.M(...)` や `c.M(...)`、`x =` の有無や `layer` の中を問わない）の順序は `E` または `c` だけで決まり、メンバの実装の要件は考慮されません。エフェクトを束縛する項目（`x = E`）や、別のエフェクトやラベルを供給元とする項目（`X by Y`、第 10 章）は、そのエフェクトを提供する項目の後になります。これらの項目自体にはセットアップも解放するものもありません。
3. 本体を評価します。
4. セットアップの逆順で `release` を実行し、その後、本体の結果（値、エラー、欠陥、または割り込み）を返します。

`release` が逆順で実行されるため、ハンドラの `release` は `requires(H)` に含まれるどのエフェクトも安全に使えます。それらのエフェクトを提供するハンドラはまだ生きており、解放されるのはその後だからです。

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

`LiveDb` は `EnvConfig` より前に書かれていますが、`LiveDb` が `Config` を要求するため、`EnvConfig` が先に開かれ、最後に解放されます。

## セットアップと `release` の最中の失敗

`release` ブロックは、セットアップがその `provide` に到達した場合に限り実行されます（`[dyn.with]`）。

- `H(args)` の引数の評価中に失敗した場合、どのセットアップもまだ実行されていないため何も解放されず、`with` はそのエラーで終了します。
- セットアップが失敗した場合（先ほどの `LiveDb(should_fail: True)` のように）、本体はスキップされます。`provide` に到達していないため `LiveDb` の `release` ブロックは実行*されず*、すでに開かれていたものがすべて逆順で解放されます。まず、失敗したセットアップ自身が `with` で開いていたもの、続いて同じ `with` の他のハンドラ（`EnvConfig`）です。

`release` の中で欠陥が起きた場合は、どの後始末もスキップされないよう一定の優先順位に従います（`[dyn.defect]`）。

- 本体が正常な値、エラー、または割り込みで終わっていた場合、`release` 内の欠陥がその `with` の結果になります。
- 本体がすでに欠陥で終わっていた場合、または枯渇により `with` が中身を閉じている最中の場合（第 13 章）は、最初の欠陥がそのまま結果として残り、各 `release` の欠陥はノート（`note: the release of handler <name> also failed: <message>`）として追記されます。
- いずれの場合も、残りのすべてのハンドラの `release` は引き続き実行されます。

## セットアップの中でリソースを開く

ハンドラは、開いている間ずっと使う自分用のリソースを必要とすることがよくあります。たとえば、リポジトリハンドラが `Pool` から接続を借りる場合です。セットアップは `provide` を囲む `with` でリソースを開き、操作がそのケイパビリティをキャプチャします。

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

`scoped with`（第 6 章）はセットアップの残りを `with` の本体にするため、波括弧を重ねなくても `provide` がその内側に入ります。

- `PooledRepo` の `release` が*先*に（`conn` がまだ開いている間に）実行され、その後で `provide` を囲む `with` が終わって接続を返します。ソースコードの入れ子が、そのまま解放の順序になります。
- 操作の中で `conn.exec(...)` を呼んでも、`Conn` は `requires(PooledRepo)` に加わりません。`PooledRepo` が要求するのは、セットアップが使う `Pool` と `Console` だけです。
- 接続を借りた後でセットアップが失敗した場合、エラーがその `with` を通るときに接続が返されます。
- `provide` より*前に*終わる `with` で開いたリソースは、その `with` の終わりで解放されます。操作がそれをキャプチャすることはできません（E4405）。

## `release` が実行されない場合

`release` はすべての正常終了、型付きエラー、欠陥、割り込みで実行されます。仕様では、`release` が実行されないか途中で打ち切られ得る状況を次の 3 つだけに限定しています（`[dyn.with]`）。

- プログラムが必要なメモリを確保できない場合。このとき解放処理が実行されるかどうかは実装定義です（`[dyn.memory]`）。
- 枯渇した `with` の中で `release` が待機した場合（`[dyn.suspend]`、第 13 章）。その `with` の中のコードすべてが再びその `with` 自身（または内側の `with`）が作ったものを待つ状態になると、待機している `release` はそこで打ち切られ、`Exit.attempt` でも観測されません。ただし `Tasks`、`Task.Background`、`Generator` の `release` は打ち切られず、自分が待っているコードを閉じてアンワインド完了を待ちます。
- プロセス自体が突然終了した場合（Ctrl-C などの OS シグナル、外部関数による `abort` の呼び出し、あるいは同じスレッド上で別の実行（launch）がすでに進行中の状態でもう一度 `@export` 関数を呼んだ場合。第 17 章）。それ以降の Emela コードは実行されません。

それ以外のすべてのケースでは、`with` に入ることと出ることは厳密に対応します。

## 0.30 より前のハンドラを書き換える

0.29 までは、ライフタイムを持つハンドラを、*フィールド*、`Self(...)` でハンドラ値を構築する `init` ブロック、`self` を通してフィールドを読む `release` ブロックを持つ `handler` として書いていました。`FakeSession` であれば、次のような書き方です。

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

バージョン 0.30 はこの形を警告付きで受け付け、0.31 はこの形を取り除きます（`[effect.handler]`）。

| 以前の書き方 | 今の書き方 | 0.30 の警告 |
|---|---|---|
| `init(param: B)` を持つ `handler H(field: A): E` | `dyn handler H(param: B) -> E`。セットアップが以前の `init` にあたる | W4004 |
| `init` の最後の `Self(field: value)` | `field = value` の後に `provide { ... }` | W4004 |
| 操作や `release` の中の `self.field` | キャプチャした束縛 `field` | W4004 |
| 操作の中の `console <- Console` | `provide` を囲む `with console = Console { ... }` | W4003 |
| `effect` の中の `handler Open(path: String): File` | `dyn handler Open(path: String) -> File` | W4004 |
| `init` の中の `conn = Pool.Lease(...)` | `provide` を囲む `with conn = Pool.Lease(...) { ... }` | W4005 |
| `init` も `release` もない `handler H(): E` | `handler H: E`。`H` として開く | W4004 |

引数を渡してハンドラを開く側と、そのエフェクトを使う関数は、変える必要がありません。

## まとめ

- リソースは値のデストラクタではなく、`with` にスコープされた `dyn handler` によって管理されます。セットアップが取得し、`provide` が操作を渡し、`release` が後始末をします。
- セットアップが `provide` に到達したすべてのハンドラについて、本体が正常に返る・失敗する・欠陥で停止する・割り込まれるのいずれであっても、`release` が 1 回実行されます。
- セットアップのどの経路も、`provide` か `Never` 型の式で終わります。
- `release` のエラー集合 `E` は空でなければならず、（`Yield` を除き）中断し得る操作を呼び出すことができ、実行中に割り込まれません。
- 1 つの `with` の中では、引数が `with` の外側で左から右へ評価され、セットアップが要件順に実行され、`release` はその逆順で実行されます。
- セットアップは `provide` を囲む `with` で他のリソースを開けます。それらは所有ハンドラの `release` の*後*に解放されます。
- `release` の欠陥によって残りの `release` がスキップされることはありません。本体がすでに欠陥で停止していた場合（または枯渇で閉じている場合）、`release` の欠陥はノートとして記録されます。

第 12 章では、ハンドラと `release` の土台の上に、ジェネレータと `for` によるプル型の中断を導入します。

---

[← 10. エフェクトとハンドラを定義する](10-effects-and-handlers.md) | [目次](README.md) | [12. ジェネレータと `for` →](12-generators.md)
