# 10. エフェクトとハンドラを定義する

[目次](README.md) | [English](../10-effects-and-handlers.md) | **日本語**

第 6 章では標準ライブラリのエフェクトとハンドラを使いました。この章では、自分でそれらを宣言する方法を解説します。`effect` は操作のインターフェースを定義し、`handler` と `dyn handler` はそれらを実装し、ケイパビリティ値（`use E`）は特定のハンドラをその `with` の外へ漏らさずに明示的に渡せるようにし、ハンドラメンバはスコープ付きリソースをオンデマンドで開き、`layer` はハンドラやハンドラメンバを束ね、ラベルは 1 つのエフェクトの 2 つの用途を区別します（`[effect]`）。

## エフェクトとハンドラを宣言する

`effect` は呼び出し側が実行できる操作を列挙します（`[effect.decl]`）。ハンドラは 1 つ以上のエフェクトのすべての操作を実装します。宣言の方法は `handler`（`[effect.handler]`）と `dyn handler`（`[effect.dyn-handler]`）の 2 つです。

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

- `handler SilentLogger: Logger` は*静的*なハンドラです。持っているのは操作だけで、パラメータも、準備することも、後始末することもありません。操作の引数だけから答えるハンドラや、`SystemConsole` のようにそのモジュールの外部関数を呼び出すハンドラ（第 17 章）に向いています。
- `dyn handler PrefixLogger(prefix: String) -> Logger` は*動的*なハンドラです。本体は 1 つのブロックで、`with` に入るときに実行されます。`provide { ... }` の外側はすべて*セットアップ*です。`provide` が操作を渡し、`with` の本体はその時点で実行されます。操作は、無名関数と同じように（第 3 章）、パラメータとセットアップの束縛を*キャプチャ*します。ここでは `prefix` と `console` です。`provide` には `release` ブロックも書けます。これは第 11 章で扱います。
- `dyn handler` のパラメータの型は明示します。呼び出し側は `with` の箇所で `PrefixLogger(prefix: "app")` のように引数を渡します。引数は、どのセットアップも実行される前に `with` の外側で評価されます（`[effect.with]`）。
- 操作のパラメータの型と戻り値の型は `effect Logger` から決まります。ハンドラでは戻り値の型を省略します。各パラメータは（無名関数のパラメータと同じく）パターンであり、エフェクト宣言に一致する型注釈を任意で添えられます（`fn info(_)`、`fn info(msg: String)`）。エフェクト側が `suspend fn` 操作として宣言していても（第 13 章）、ハンドラの実装は通常の `fn` で書きます（ハンドラ内に `suspend fn` と書くとコンパイルエラー E4017）。別の関数・メソッド・ケイパビリティ操作へ直接転送する操作は `fn name by e` とも書けます（第 14 章）。
- `PrefixLogger` は `Console` を使っています。ハンドラは要件を書きません。セットアップ、操作、`release` が使うエフェクトがそのハンドラの*要件*（`requires(H)`）になり、ハンドラを `with` に置いた場所で提供されなければなりません。要件はハンドラ側に留まるため、`PrefixLogger` を別のハンドラに差し替えても `work` の `uses` は一切変わりません。
- `provide` の中の操作は、外側のエフェクトを*名前で*使うことはできません（E4301）。操作の宣言にも、その呼び出し側にも、そのエフェクトは書かれていないからです。`with console = Console { ... }` のように、セットアップが先に束縛します（この項目については後述します）。そのエフェクトを名前で使う関数を呼び出すには、キャプチャしたケイパビリティをその呼び出しに提供します（`with Console by console { show(msg) }`）。操作自身の内側の `with` が提供するエフェクト、ホストエフェクト、ホスト種別、そのモジュールの `External` は、束縛する必要がありません。
- 静的な `handler` でも同じです。0.30 では、静的なハンドラの操作が別のエフェクトを名前で使っても、警告（W4003）付きでコンパイルできます。0.31 ではエラーになります。
- `effect` 内の操作は `fails E` を宣言できます。その実装は `E` の範囲内のエラーしか発生させられないため、ハンドラを差し替えても呼び出し側の `E` が変わることはありません。
- 操作名が衝突しない限り、1 つのハンドラが複数のエフェクトを実装できます（`dyn handler SystemTx(conn: Connection) -> Query + Execute`、`handler Offline: Http + Clock`）。操作の本体や `release` の中では、`self` がそのハンドラのケイパビリティであり、`use Logger` 型のパラメータへ渡すことができます。セットアップの中にはまだ存在しません（E2108）。
- エフェクトもハンドラも通常の型パラメータを取れます（`effect State[S]`、`dyn handler Memory[S](value: S) -> State[S]`）。ハンドラのすべての型パラメータは、そのエフェクトか、いずれかのパラメータの型に現れる必要があります（E4013）。型引数は各 `with`・`layer` の箇所で 1 回決まります（`[effect.with]`）。
- `with` や `layer` の項目は、そのために何かが作られたり実行されたりする場合、引数がなくても括弧を付けます（`[effect.with]`）。`dyn handler`（`AppLogger()`）、組み込みハンドラ（`Tasks()`、`Queue(...)`、`Generator(...)`）、`layer`（`Platform()`、`AppBase()`）、`dyn handler` のメンバ（`Vault.Open(...)`）は括弧が必須です（E4108、引数が足りない場合は E4104）。静的なハンドラ（`SystemConsole`、`SilentLogger`）には括弧を付けてはなりません（E4104）。

ソースコードで宣言するエフェクトには、少なくとも 1 つの操作またはハンドラメンバが必要です。どちらも持たないのは組み込みのホストエフェクト `Async`（`[effect.host]`）・`Io`（`[effect.host-access]`）とモジュールごとの `External` エフェクト（`[effect.external]`）だけです。モジュール内で宣言されたハンドラはそのモジュールの `External` をセットアップ・`release`・操作本体から取り除きますが、`Io` は取り除きません。ホストを呼び出すハンドラはすべて `with` の `R` に `Io` を残します（第 15 章、第 17 章）。`ProcessHost` と `PageHost` はエフェクトではなく*ホスト種別（host kind）*であり、プログラムを起動するホストの種類に対する要件であって、操作もハンドラも持ちません（`[effect.host-kind]`）。

> **0.30 より前に書かれたコード。** 0.29 までは、パラメータを持つハンドラを、フィールドと `init` ブロックと `Self(...)` を持つ `handler` として書いていました。この形は 0.30 でも警告（W4004）付きでコンパイルできますが、0.31 で取り除かれます。書き換え方は第 11 章の最後で説明します。

## `State` と状態を持つハンドラ

Emela の値は決して変化せず、ハンドラがキャプチャした束縛も変化しません。インメモリストアや呼び出しを記録するテストハンドラのように、ハンドラが可変な状態を必要とする場合は、標準ライブラリの `State[S]` エフェクト（`Std.State`、`[effect.state]`）を使います。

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

- `State[S]` は `get() -> S`、`set(value: S) -> ()`、`update(f: fn(S) -> S) -> ()` を提供します。`update` の `f` は純粋であるため、複数のタスクが状態を共有している場合でも `update` はアトミックに実行されます（第 13 章）。
- `with data = State(initial) { body }` は新しい状態を開き、それを `use State[S]` 型の `data` に束縛します（`[effect.state]`）。このような束縛は次の節で説明します。状態は `with` の終了とともに終わり、`body` がエラーで失敗すると破棄されてエラーだけが伝播します（失敗時にも状態を保持したい場合は `body` の中で `escape` します）。
- `MemoryStore` は状態をパラメータとして受け取るため、ハンドラを開いたコードが後から状態を読めます。状態を外に見せないハンドラは、代わりに自分のセットアップの中で状態を開きます（`dyn handler MemoryStore() -> Store { with data = State(Map.empty()) { provide { ... } } }`）。
- 2 つの状態は、同じ型であっても名前で区別されます（`with hits = State(0), misses = State(0)`）。状態を名前で提供するには、ラベルを宣言します（後述）。

> **0.30 での名前による `State`。** 仕様では、`State[S]` のように型パラメータを持つエフェクトは、ケイパビリティかラベルを通してしか使えません（`[effect.decl]`）。バージョン 0.30 では、名前で使うこともできます。`with State(0) { ... }` は `State[Int]` を提供し、`st <- State[Int]` がそれを使います。標準ライブラリのテストハンドラは、0.30 ではこの形で状態を読みます（第 8 章）。後のバージョンでは状態を引数として受け取るようになり、そのバージョンは名前による使用を受け付けません。本書が `State` を名前で使うのは、これらのテストハンドラと組み合わせる場合だけです。

## 名前付き `with` 項目とケイパビリティ型 `use E`

`with` の無名項目はそのエフェクトを*名前で*提供するため、ブロック内のどのコードもエフェクトエイリアス（`log <- Logger`）を通じて利用できます。同じエフェクトのインスタンスを同時に 2 つ使いたい場合や、特定のハンドラを関数へ明示的に手渡したい場合は、項目に名前を束縛します（`[effect.with]`、`[effect.use]`）。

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

- `app` と `audit` は*ケイパビリティ*（または*ケイパビリティ値*）です。開いているハンドラを表す値であり、型は `use Logger` です。操作はケイパビリティに対して直接呼び出します（`primary.info(msg)`）。
- 第 6 章のとおり、1 行に収まらない `with` の項目リストは括弧で囲み（`with (item1, item2, ...) { ... }`）、1 行に 1 項目ずつ、末尾のカンマ付きで書きます（`[effect.with]`、`[fmt.wrap]`）。
- 名前付き項目は名前による提供を行いません。`with app = PrefixLogger(...)` は `app` という束縛を通じてのみハンドラを利用可能にし、`log <- Logger` や同じ `with` 内の他項目の要件に対して `Logger` を提供しません。また、名前付き項目が後続の項目で上書きされることもありません。
- `layer`（後述）を名前付き項目として束縛することはできません（`with x = Platform()` はコンパイルできません）。
- `log <- Logger` は*エフェクトエイリアス*であり、値ではありません。書けるのは `log.op(...)` と `log.op`、および呼び出しの引数（次節）だけです。データに格納したり、返したり、別の名前に束縛したりするとコンパイルエラーになります（E4404）。
- `use E` は型であり、パラメータ、`type` や `enum` のフィールド、タプル、リスト、戻り値の型に書けます。複数のエフェクトを実装するハンドラは `use E1 + E2` 型の値を生成し、これは `use E1` が期待される場所へ渡せます（`E1` の操作だけに狭められます）。制約のない型パラメータ `[C]` はケイパビリティ型をそのまま受け入れます。`use E` は `Eq`・`Ord`・`Show` のどれも満たさないため、2 つのケイパビリティを `==` で比較することはできません。
- ケイパビリティ（または型の中にケイパビリティを含む値）をハンドラの引数として渡すと、そのケイパビリティは `captures(H)` に記録され、そのハンドラを開く `with` の `R` に残ります（`[type.rules]`）。`captures(H)` は `with` の外側から来るため同じ `with` の項目によっては提供されず、外側の `with` がそのライフタイムや中断可能性を引き続き追跡します（第 14 章、第 15 章）。

### エフェクトの提供元を束縛する

エフェクトを名前で使う関数から、ケイパビリティを受け取る関数を呼びたいことがあります。名前付き項目の右辺にハンドラではなく*エフェクト*を書いた `x = E` は、すでに `E` を名前で提供しているケイパビリティを束縛します（`[effect.with]`）。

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

- `with log = Logger { ... }` はハンドラを開きません。セットアップも `release` も実行されません。要件として `Logger` を要求するため `sign_in` には引き続き `uses { Logger }` があり、それを提供しているハンドラにブロックの中で `log` という名前を付けます。
- `ConsoleLogger` のセットアップが `Console` に対して行っているのも、これと同じことです。その操作は `console` をキャプチャします。
- ブロックの内側の `with` が `Logger` をあらためて提供しても、`log` は元のハンドラを指し続けます。
- すべての名前付き項目と同じく `x = E` は名前による提供を行いません。また、ハンドラ自体はより長く生きていても、`x` がその `with` の外へ出ることはできません（E4405）。
- エフェクトエイリアスを引数に書くのは、同じことの省略形です（`[effect.use]`）。`sign_out` の `audit(log, user)` は、新しい名前 `h` を使った `with h = Logger { audit(h, user) }` を意味します。ケイパビリティはその呼び出しの間だけ存在するため、呼び出しの結果がそれを保持することはできず（E4405）、その呼び出しは末尾呼び出しにもなりません（第 4 章）。`with` の項目にエイリアスをこの形で渡すことはできないので（E4404）、外側を `with log = Logger` で囲みます。
- `State`、`Tasks`、`Queue`、`Semaphore`、`Generator` は、いずれもエフェクトとその組み込みハンドラの両方の名前です。名前付き項目では括弧の有無で区別します。`with sem = Semaphore(permits: 1)` は新しいセマフォを開き、`with sem = Semaphore` はすでに提供されているセマフォを束縛します。（ほかの 4 つは型パラメータを持つため、名前では提供されません。）
- ホストエフェクトは束縛できません（`with io = Io` は E4402）。それを提供するハンドラが存在しないためです。

## ハンドラメンバ

データベースプールが接続を開く、ファイルシステムがファイルを開く、セマフォが許可を付与するといったように、エフェクト自身がスコープ付きリソースをオンデマンドで開くファクトリとして振る舞うことがあります。そのために、エフェクトは*ハンドラメンバ*を宣言できます（`[effect.decl]`、`[effect.dyn-handler]`）。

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

- `Vault` のすべてのハンドラは `Open` を実装しなければなりません。`effect Vault` の宣言から決まるため、実装では `->` の後ろのエフェクトと `fails` を書かず、パラメータの型も省略できます。本体は、自分の `provide` を持つセットアップです。
- メンバの実装は、外側のハンドラのセットアップが束縛したもの（ここでは `console`）をキャプチャします。操作と同じ規則に従い、自分のセットアップの中でも、外側のエフェクトを名前で使うことはできません（E4301）。外側のハンドラが束縛するエフェクトは、外側のハンドラ（`ConsoleVault`）の要件です。
- ハンドラメンバは、名前付き `with` 項目（`with bucket = Vault.Open(...)`、またはケイパビリティ経由の `with bucket = vault.Open(...)`）、無名 `with` 項目（`with Vault.Open(...)`、そのエフェクトを名前で提供する）、または `layer` の中（次節）で開けます。それ以外の場所に書くとコンパイルできません（E4106）。その `with` が終わるときに `release` が実行されます。
- 開くときや解放するときに中断し得るハンドラメンバは、`suspend dyn handler` として宣言します（第 13 章の `Semaphore.Permits` がその例です）。`suspend` がない場合、そのセットアップと `release` は中断できません（E4303）。
- エフェクトは、パラメータもセットアップも持たないハンドラのために、静的なメンバ（`handler ReadOnly: ReadFiles`）も宣言できます。実装は `handler ReadOnly { ... }` と書き、括弧なしで開きます（`with files = Sandbox.ReadOnly`）。

## `layer` でハンドラを束ねる

実際のアプリケーションでは多数のハンドラを配線し、ハンドラどうしが互いのエフェクトに依存し合うことがよくあります。`layer` は、`with` や別の `layer` の中でまとめて開くハンドラ、ハンドラメンバ、他のレイヤを束ねます（`[effect.layer]`）。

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

- `layer` 内の項目の並び順に意味はありません。`AppLive` では、`AppLogger` のセットアップが `Config` を使っているにもかかわらず `AppLogger()` を `StaticConfig` より先に書いています。（操作とは異なり、セットアップではエフェクトを名前で使えます。）コンパイラが `requires(H)` からセットアップの順序を決定し、その逆順で `release` を実行します（`[dyn.with]`、第 11 章）。
- `layer` は具体的な型を持つパラメータを宣言できます（`layer AppLive(name: String)`）。ケイパビリティパラメータ（`use E`）やケイパビリティに束縛された型も取れます。引数は `with` や別の `layer` で開くときに渡し、どのセットアップも走る前に `with` の外側で一度だけ評価されます。パラメータを持たないレイヤは空の括弧を付けて開きます（`AppBase()`、`Platform()`）。
- `layer` 内の項目には引数を渡せますが（`StaticConfig(name:)`、`Vault.Open(scope: "orders")`）、レイヤ項目には評価順序がないため、その引数は純粋な式（`E` と `R` が空であり、`Io` も不可）でなければなりません。レイヤ自身のパラメータを参照したり、純粋な関数で組み合わせたりすることはできます。エフェクトやエラーを伴って計算した値を渡すには、レイヤのパラメータとして受け取るか、`with` の箇所でハンドラを別途並べます。
- `layer` にはハンドラメンバ項目も含められます。エフェクト名経由（`Vault.Open(scope: "orders")`）でも、レイヤのケイパビリティパラメータ経由（`vault.Open(scope: "orders")`）でも書け、メンバのエフェクトを名前で提供します。名前付き項目（`x = ...`）は `layer` に書けません。
- 1 つの `layer` 内で同じエフェクトを提供する項目を 2 つ書くとコンパイルエラーになります。レイヤ間やハンドラ要件の循環もコンパイルできません。
- レイヤは一部の要件を未解決のまま残し、外側の `with` から提供させることができます。`with` でレイヤの後ろにハンドラを並べる（`with AppLive(name: "billing"), StaticConfig(name: "staging")`）とそのハンドラだけが差し替わり、上書きされた側のハンドラはセットアップすら実行されません（`[effect.with]`）。

## ラベルと `X by S`

名前付き項目は、ケイパビリティを渡すことで 1 つのエフェクトの 2 つのハンドラを区別します。そうではなく、2 つの役割をどちらも*名前で*提供し、`with` の内側で呼ばれるすべての関数へ届けたい場合は、*ラベル*を宣言します。ラベルは、別のエフェクトと同じ操作を持つエフェクトです（`[effect.label]`）。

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

- `effect AuditLog of Console` は、`Console` を*基底エフェクト*とするラベル `AuditLog` を宣言します。操作は `Console` のものと同じですが、`R` では両者が区別されるため、`sign_in` の型を見れば、コンソールだけでなく監査ログにも書き込むことが分かります。
- 項目 `X by S` は、*供給元* `S` が表すハンドラによって、エフェクトまたはラベル `X` を名前で提供します。供給元には次のものを書けます。
  - 開くハンドラまたはハンドラメンバ（`Prefixed(prefix: "[audit] ")`）。書き方は `with` の項目と同じで、セットアップと `release` も通常どおり実行されます。
  - すでに提供されている別のエフェクトまたはラベル。`AuditLog by Console` は監査ログを通常のコンソールへ流し、`Console by AuditLog` は `greet` のように `Console` しか知らないコードに監査ログを使わせます。
  - ケイパビリティ。`log: use Console` があれば、`with Console by log { greet("Ada") }` はケイパビリティを名前による提供に戻します。`log = Console` の逆にあたります。
- `X by S` が提供するのは `X` だけです。ハンドラが他のエフェクトも実装していても、それらは提供しません。名前に束縛すること（`x = AuditLog by ...`）も、`layer` に並べることもできません。
- 供給元が要求するものは、同じ `with` の他の項目が満たせます。`Prefixed` 自身は `Console` を要求し、ここでは `SystemConsole` がそれを提供しています。
- 提供されていないラベルは、他のエフェクトと同じくエラーになります（E4301）。自動的に基底エフェクトへ切り替わることはないため、監査ログが気付かないうちに通常の出力へ混ざることはありません。
- ラベルはハンドラの実装対象にもケイパビリティの型にもなりません。ハンドラが実装するのは `AuditLog` ではなく `Console` であり（E4003）、パラメータの型は `use Console` と書きます（E2106）。`with audit = AuditLog` は、`AuditLog` を提供しているケイパビリティを `use Console` 型で束縛します。
- 基底エフェクトにできるのは Emela で宣言されたエフェクトで、型引数はすべて書きます。`effect Hits of State[Int]` は状態に独自の名前を与え、`with Hits by State(0)` で提供します。ラベル、ホストエフェクト、`Tasks` のような組み込みエフェクトは基底エフェクトにできません（E4201）。

## ケイパビリティが漏洩できない理由

ケイパビリティが有効なのは、そのハンドラを開いた `with` が生きている間だけです。その `with` が終わればハンドラの `release` が実行され、リソースはもう存在しません。そのため型システムは、ケイパビリティが（直接であっても、データ構造の中であっても、クロージャにキャプチャされた形であっても）自分を作った `with` の外へ出ることを禁止します（`[effect.escape]`）。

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

クロージャ `|| log.info("hi")` は `log` をキャプチャしているため、その `R` にケイパビリティ `log` が含まれます。これを `with log = ConsoleLogger()` から返してしまうと、`ConsoleLogger` がすでに終わった後で `log.info("hi")` を呼び出せてしまいます。同じクロージャを `with` の*内側*で `List.each` に渡すのであればスコープを出ないため問題ありません。

エラーも抜け道にはなりません。`error` のフィールドの型はケイパビリティを保持できないため、`error Broken(log: use Logger)` はコンパイルできません（E4411、`[error.decl]`）。ケイパビリティをその `with` の内側で受け渡すには、普通の値として返します。

エフェクトエイリアス（`log <- Logger`）の振る舞いは異なります。これは特定の `with` に紐づくケイパビリティではありません。`log.info("hi")` を呼ぶクロージャの `R` に含まれるのは `Logger`（エフェクト名）なので、自由に返すことができ、最終的に呼び出された場所で有効な `Logger` ハンドラが使われます。

## まとめ

- `effect` は操作（任意で `fails` を持ち、`uses` は持てない）と任意のハンドラメンバを宣言します。準備することがなければ静的な `handler Name: Effect` がそれらを実装し、`dyn handler Name(params) -> Effect` はセットアップを実行して `provide` で操作を渡します。操作は通常の `fn` で実装します（`suspend fn` 操作も同様）。
- 操作はセットアップのパラメータと束縛をキャプチャし、外側のエフェクトを名前では使いません。セットアップが `with x = E` で束縛します。ハンドラの要件は推論され、ホストに到達するハンドラは `R` に `Io` を残します。
- `with` や `layer` の項目のうち、何かを実行したり開いたりするものには括弧を付け（`AppLogger()`、`Platform()`、`Vault.Open(...)`）、静的なハンドラ（`SystemConsole`、`SilentLogger`）には付けません。
- 可変な状態は `State[S]` に置きます。`with st = State(initial)` で開き、それを使うハンドラへケイパビリティとして渡します。
- 名前付き `with` 項目（`with x = H`）は `use E` 型のケイパビリティ値を束縛し、`E` を名前では提供しません。`with x = E` はすでに `E` を提供しているケイパビリティを束縛し、引数に書いたエフェクトエイリアスは 1 回の呼び出しについて同じことをします。ケイパビリティは関数に渡したり、狭めたり（`use E1 + E2` から `use E1`）、ハンドラメンバ経由で開いたり（`x = E.M(...)`）、ハンドラに引数として渡したり（`with` の `R` に `captures(H)` として入る）できます。
- `layer` はハンドラ、ハンドラメンバ、他のレイヤを束ね、パラメータ（`use E` ケイパビリティを含む）も取れます。セットアップの順序は項目の要件に従い、`with` の後ろに並べた項目はレイヤ内のハンドラを上書きします。
- ラベル（`effect L of E`）は、エフェクトの 2 つ目の役割に `R` の中で独自の名前を与えます。`X by S` は、ハンドラ、別のエフェクトやラベル、またはケイパビリティを供給元として、エフェクトやラベルを名前で提供します。
- ケイパビリティは、直接・データ構造内・クロージャのキャプチャのいずれであっても、自分を作った `with` の外へ漏洩できません。エラーはケイパビリティを保持できません。

第 11 章ではハンドラのライフサイクル全体を掘り下げ、セットアップと `release` があらゆる終了経路で確定的なリソース解放をどのように保証するかを見ていきます。

---

[← 9. トレイト](09-traits.md) | [目次](README.md) | [11. リソースのライフタイム →](11-resources.md)
