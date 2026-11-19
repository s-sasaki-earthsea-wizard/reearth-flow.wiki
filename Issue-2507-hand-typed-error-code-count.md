upstream の [reearth/reearth-flow#2507](https://github.com/reearth/reearth-flow/issues/2507)（"The hand-typed error-code count breaks on almost every merge"）について、原因の解説と、調査・検証の結果をまとめる。
コードの引用とリンクは、調査時点の upstream main である [`3558c81ec`](https://github.com/reearth/reearth-flow/commit/3558c81ecaf43b3d51bd2cf548448317add1afb6) に固定している。
調査と検証は 2026-11-20 に行った。

## 要約

- 原因は、15 個の TOML ファイルに散らばったエラーコードの件数を、テストの中に1行の数字として手で書いていることである。
  データが増えるたびに変わって当然の値を、テストの期待値として固定している（3 節「そもそも何がまずいのか」）。
- git の 3-way マージは行単位でテキストを合わせるだけで、足し算はしない。
  両側でコードを追加したブランチを取り込むと、この数字はほぼ必ずずれる。
- PR #2468 のマージコミット `67d6f990b` では、件数の行が衝突しないまま、古い数字が残った。
  CI の `test-rs` はこのコミットで `37` 対 `34` で失敗していた。
  Docker 上でもこのコミットのテストを流し、同じ値で失敗することを再現した。
- issue 本文の「`error-codes.json` は CI で一切チェックされていない」は誤りである。
  CI の `check-schema` が JSON を再生成して差分を検査している。
  TOML だけにコードを足した版で `check-schema` が失敗することを、Docker 上で確認した。
- 修正案は、案1（件数の assert を消す）が最も素直である。
  案2 は、今の `build.rs` のように enum と同じエントリから件数を出すなら、必ず成り立つ比較になる。
  案3 の「2つの穴を同時に塞ぐ」は過大評価である。

## 1. 問題の概要

`engine/runtime/diagnostics/src/lib.rs` のテストに、登録されているエラーコードの件数を手で書いた assert がある（[`lib.rs:42-46`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/lib.rs#L42-L46)）。

```rust
assert_eq!(
    ErrorCode::ALL.len(),
    78,
    "update this count when adding registry codes"
);
```

エラーコードを追加する PR は、この数字も書き換えなければならない。
そして main を取り込むたびに、この数字が合わなくなる。
この行は 2026-08-20 に作られてから 2026-11-13 までに 22 回書き換えられた（15 → 78、作成を含めて 23 コミット）。
#2507 の起票後も、8 本の PR の本文がこの issue に言及している。

## 2. 仕組み

### 2-1. 全体の流れ

```mermaid
flowchart TD
  T["engine/schema/error-codes/*.toml<br/>15 ファイル、計 78 件"]
  G["$OUT_DIR/error_codes.rs<br/>enum ErrorCode と ErrorCode::ALL"]
  C["reearth-flow-diagnostics<br/>クレート"]
  X["lib.rs のテスト<br/>ALL.len() == 78<br/>（問題の行）"]
  J["engine/schema/error-codes.json<br/>コミットされる生成物"]
  K["CI の check-schema<br/>JSON を再生成<br/>git diff で検査"]
  T -->|"build.rs（コンパイル前に cargo が実行）"| G
  G -->|"include!（lib.rs:9）"| C
  C --> X
  C -->|"cli の schema-error-codes"| J
  J --> K
```

コードの定義元は TOML である。
Rust の enum は、cargo が `build.rs` を実行したときに生成される。
cargo が `build.rs` を実行するのは、初回のビルドと、`build.rs` が `cargo:rerun-if-changed` で指定したもの（`build.rs` 自身、TOML のディレクトリ、各 TOML ファイル）が変わったときである（[`build.rs:66-80`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/build.rs#L66-L80)）。
JSON は、生成された enum を cli が書き出したものをコミットしている。

### 2-2. 生成コードの取り込み

[`lib.rs:9`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/lib.rs#L9)

```rust
include!(concat!(env!("OUT_DIR"), "/error_codes.rs"));
```

- 名前の後ろに `!` が付いたものはマクロである。
  関数と違い、コンパイル時にコードへ展開される。
- `env!("OUT_DIR")` は環境変数をコンパイル時に読む。
  `build.rs` を持つクレートには、cargo が `OUT_DIR` として出力ディレクトリを渡す。
  場所は cargo が出力先の設定に従って決める（既定では `target/` の下）。
- `concat!` は文字列リテラルをコンパイル時に連結する。
- `include!` はそのファイルの中身を、ソースコードとしてここに貼り込む（C の `#include` に近い）。

リポジトリにあるのは、`build.rs` の中のテンプレートである。
`git grep 'pub enum ErrorCode'` で見つかるのは、テンプレートの [`build.rs:139`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/build.rs#L139) だけである。
78 個のバリアントが並んだ定義は、ビルドしたときに `OUT_DIR` の中にだけできる。

### 2-3. TOML の読み込み

[`build.rs:7-20`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/build.rs#L7-L20)

```rust
#[derive(Deserialize)]
struct RegistryFile {
    codes: Vec<RegistryEntry>,
}

#[derive(Deserialize)]
#[serde(deny_unknown_fields)]
struct RegistryEntry {
    code: String,
    category: String,
    default_disposition: String,
    message: String,
    help: Option<String>,
}
```

- `#[...]` は属性（attribute）である。
  `#[derive(Deserialize)]` を付けると、serde がこの構造体を TOML から作るコードを自動生成する。
- TOML の `[[codes]]`（テーブルの配列）が `Vec<RegistryEntry>` に対応する。
- `Option<String>` は「値があるかもしれない」型で、`Some(値)` か `None` のどちらかになる。
  Rust には null がないので、省略できるフィールドはこう書く。
- `deny_unknown_fields` を付けると、知らないキーがあったときにビルドが失敗する。

### 2-4. ファイル列挙のイテレータ

[`build.rs:70-76`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/build.rs#L70-L76)

```rust
let mut entries: Vec<RegistryEntry> = Vec::new();
let mut paths: Vec<PathBuf> = fs::read_dir(&registry_dir)
    .expect("error-code registry dir engine/schema/error-codes must exist")
    .filter_map(Result::ok)
    .map(|e| e.path())
    .filter(|p| p.extension().is_some_and(|ext| ext == "toml"))
    .collect();
```

- `let mut`：Rust の変数はデフォルトで変更不可である。
  変更したいものにだけ `mut` を付ける。
- `.expect("...")`：`Result` が `Err` ならメッセージ付きで panic する。
  `build.rs` の中で panic すると、それがビルドエラーになる。
- `filter_map(Result::ok)`：`Result` を `Option` に変え、`Some` だけを残す。
  つまり、読めなかったエントリを黙って捨てている。
- `|e| e.path()` はクロージャ（無名関数）である。
  `|引数| 本体` と書く。
- `.collect()`：イテレータを集めてコレクションにする。
  何に集めるかは、左辺の型注釈 `Vec<PathBuf>` から決まる。

### 2-5. 重複チェック

[`build.rs:88-93`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/build.rs#L88-L93)

```rust
entries.sort_by(|a, b| a.code.cmp(&b.code));
for pair in entries.windows(2) {
    if pair[0].code == pair[1].code {
        panic!("duplicate error code `{}` in registry", pair[0].code);
    }
}
```

`windows(2)` は、隣り合う2要素を1つずつずらしながら見ていくスライディングウィンドウである。
ソートしたあとなら重複は必ず隣に並ぶので、これで検出できる。

### 2-6. コード生成

[`build.rs:136-175`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/build.rs#L136-L175) から抜粋（省略した箇所は `// ...` で示す）

```rust
let generated = quote! {
    // ... (doc comment and #[derive(...)] omitted)
    pub enum ErrorCode {
        #(
            #[serde(rename = #strs)]
            #variants,
        )*
    }

    impl ErrorCode {
        pub const ALL: &'static [ErrorCode] = &[ #( ErrorCode::#variants, )* ];

        // ... (as_str omitted)

        pub fn category(&self) -> crate::types::ErrorCategory {
            match self { #( ErrorCode::#variants => crate::types::ErrorCategory::#categories, )* }
        }

        // ... (default_disposition, default_message and default_help omitted)
    }

    // ... (impl std::fmt::Display for ErrorCode omitted)
};
```

- `quote!` は Rust コードをテンプレートとして組み立てるマクロである。
  `build.rs` の実行時にトークンの列（`TokenStream`）を作り、177-179 行目でそれを文字列にして `OUT_DIR/error_codes.rs` に書き出す。
  `#変数` で値を埋め込み、`#( ... )*` で繰り返し対象（ここでは Vec）の要素数だけ中身を繰り返す。
- `&'static [ErrorCode]` は「プログラムが終わるまで生きている、`ErrorCode` のスライスへの参照」である。
  `'static` はライフタイムを表す記法である。

実際に生成されたコードを `rustfmt` で整形すると、次のようになる（`3558c81ec` を Docker でビルドしたときの `OUT_DIR/error_codes.rs` から抜粋）。

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, serde :: Serialize, serde :: Deserialize)]
pub enum ErrorCode {
    #[serde(rename = "cesium3dtiles.empty_geometry")]
    Cesium3dtilesEmptyGeometry,
    // ...
    #[serde(rename = "gltf.zero_face_solid")]
    GltfZeroFaceSolid,
    // ...
}
impl ErrorCode {
    pub const ALL: &'static [ErrorCode] = &[
        ErrorCode::Cesium3dtilesEmptyGeometry,
        ErrorCode::Cesium3dtilesMissingSchemaKey,
        // ...
    ];
    // ...
    pub fn category(&self) -> crate::types::ErrorCategory {
        match self {
            ErrorCode::Cesium3dtilesEmptyGeometry => crate::types::ErrorCategory::Geometry,
            ErrorCode::Cesium3dtilesMissingSchemaKey => crate::types::ErrorCategory::Schema,
            // ...
        }
    }
    // ...
}
```

生成されたファイルでは、enum のバリアントは 78 個、`ALL` にも 78 個が並び、ワイルドカード `_ =>` の腕は1本もなかった（4 節の 2）。
enum も `ALL` も各 `match` も、同じ `variants` という Vec から展開されている。
だから今の `build.rs` のままなら、`ALL.len()` は、`build.rs` が読み込んだ TOML のエントリ数と必ず同じになる。

### 2-7. 問題のテスト

[`lib.rs:11-47`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/lib.rs#L11-L47) から抜粋（省略した箇所は `// ...` で示す）

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use pretty_assertions::assert_eq;

    // ... (another test at lines 16-22 omitted)

    #[test]
    fn every_code_has_registry_metadata() {
        // ... (comment lines 26-28 omitted)
        for code in ErrorCode::ALL {
            assert!(!code.as_str().is_empty());
            assert!(code.as_str().contains('.'));
            assert!(!code.default_message().is_empty());
            assert!(
                code.default_help().is_some_and(|h| !h.is_empty()),
                "missing `help` in error-codes TOML for {}",
                code.as_str()
            );
            let _ = code.category();
            let _ = code.default_disposition();
        }
        assert_eq!(
            ErrorCode::ALL.len(),
            78,
            "update this count when adding registry codes"
        );
    }
```

- `#[cfg(test)]`：テスト用にコンパイルするときだけ有効になるモジュールになる。
  普通は `cargo test` がこのコンパイルを行う。
- `use super::*;`：`super` は親モジュール（ここではクレートのルート）を指す。
  `*` で `ErrorCode` などをまとめて取り込む。
- `use pretty_assertions::assert_eq;`：標準の `assert_eq!` を、差分を色付きで表示する版に差し替えている（dev-dependency）。
- `for code in ErrorCode::ALL`：スライス `&[T]` を回すと、`&T`（参照）が1つずつ取り出される。
  メソッドは `&self` を受け取るので、そのまま `code.as_str()` と呼べる。
- `is_some_and(|h| ...)`：`Some` で、かつ条件を満たすときだけ `true` になる。
- `let _ = ...;`：戻り値を捨てる書き方である。
  `_` は「名前を付けない」パターンである。
- `assert_eq!(左, 右, "メッセージ")`：左右が違えば panic する。
  右辺の `78` が手で書いた数字である。

ループの中で `category()` を呼んでいるのは、「生成テーブルが全コードを網羅していることを確かめるため」とコメントにある（[`lib.rs:38`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/lib.rs#L38)、原文: "exercising category()/default_disposition() proves the generated tables are total"）。
しかし、各 `match` の網羅性はコンパイラがすでに保証している。
`build.rs` はワイルドカード `_` の腕を使わず、全バリアントについて腕を1本ずつ生成している（[`build.rs:149-167`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/build.rs#L149-L167)）。
そのため、生成された enum のバリアントが `match` から1つでも欠ければ、コンパイルエラー（[E0004](https://doc.rust-lang.org/error_codes/E0004.html)）になる。
ループが実行時に確かめているのは、TOML の中身にあたる値である。
コード文字列が空でなく `.` を含むこと（[`build.rs:94-108`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/build.rs#L94-L108) でも `<domain>.<reason>` 形式をビルド時に検証している）と、`message` と `help` が空でないことだ。

#### 網羅性と、`ALL` の完全性は別のもの

コンパイラが保証するのは、「生成された enum のバリアントが、各 `match` で全部扱われていること」である。
「`ALL` に全バリアントが入っていること」は別の性質で、コンパイラは確かめない。
ループも `ALL` の要素しか回らないので、`ALL` から抜けたコードには気づけない。
今の `build.rs` は enum と `ALL` を同じ Vec から作るので、両者はずれない（2-6 節）。
しかし将来 `build.rs` を変えて `ALL` からだけ1件落ちたら、`match` は網羅的なままでコンパイルが通る。
件数の assert は、このずれに気づける。

#### 件数の assert が確かめていること

件数の assert が確かめているのは、「`ALL` の長さが、人が手で書いた数字と一致するか」だけである。
各テーブルの中身や、1件足して1件消すような入れ替わりは検査していない。

それでも、総数が意図せず減ったことには気づける。
たとえば、`build.rs` がファイルを読み飛ばした場合（2-4 節の `filter_map(Result::ok)` は、ディレクトリの読み取りでエラーになったエントリを黙って捨てる）や、TOML を誤って削除した場合である。
enum・`ALL`・`match` は残りのエントリだけで整合的に生成されるので、上の網羅性のチェックには引っかからない。

同じ減少がほかの経路で見つかるかどうかは、条件による。

- 消えたコードをソースで名指ししていれば、コンパイルに失敗する。
  ほかのクレート（例: `engine/runtime/action-sink/src/file/czml.rs` の `ErrorCode::CzmlTooManyFaces`）だけでなく、diagnostics 自身も [`types.rs:209`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/types.rs#L209) で `ErrorCode::InternalDiagnosticsOverflow` を名指ししている。
  一方、どこからも名指しされていないコードが消えても、コンパイルは通る。
- CI の `check-schema` は、コミット済みの JSON と、TOML から再生成した JSON を比べる（5 節）。
  そのため差分が出るのは、コミット済みの JSON に消えたコードが残っている場合である。
  TOML から消したうえで JSON も再生成してコミットすると、差分は出ない。
  `check-schema` は、main と比べてコードが消えたかどうかは見ていない。

どちらの経路も、すべての減少を拾えるわけではない。
それでも、件数の assert は同数の入れ替えを見逃すうえ、正しい追加のたびに手での更新を求める。
コードを1件足すたびに壊れるコストに見合う守りではない。

## 3. なぜ毎回壊れるのか

3-way マージは、変更箇所（hunk）ごとに次のルールで動く。

| base から見た変更 | git の動き |
|---|---|
| 片側だけが変えた | その側の変更を採る |
| 両側が同じ内容に変えた | それを採る（衝突しない） |
| 両側が違う内容に変えた | 衝突にする |

一方、双方が別々のコードを追加し、どちらも削除しなかった場合、マージ後の正しい件数は `base + (ブランチで増えた数) + (main で増えた数)` である。
件数の行について git が出せるのは「どちらかの行」か「衝突」だけなので、両側でコードが増えていると、どの結果も正解にならない。

以下の 2 つの例は、PR #2468 のマージを `git merge-tree --write-tree` で再現し、衝突するファイルを確かめた。

### パターン A: 衝突しないまま古い値が残る

PR [#2468](https://github.com/reearth/reearth-flow/pull/2468) のコミットを upstream から追いかけた。

| 立場 | コミット | 手書きの値 |
|---|---|---|
| base（前回取り込んだ main） | [`4d1f59872`](https://github.com/reearth/reearth-flow/commit/4d1f598724f879aaa63b8d5932c4826eaee3259d) | 31 |
| ours（ブランチ側、第1親。CZML のコードを3件追加） | [`508ae5e63`](https://github.com/reearth/reearth-flow/commit/508ae5e6383bce4a568836cf361de5c0d39af4ac) | 34 |
| theirs（main 側、第2親。[#2478](https://github.com/reearth/reearth-flow/pull/2478) で +2、[#2487](https://github.com/reearth/reearth-flow/pull/2487) で +1） | [`0e3d16931`](https://github.com/reearth/reearth-flow/commit/0e3d16931f69e74d2491ad50af6a58e5f94e12c6) | 34 |
| マージ結果 | [`67d6f990b`](https://github.com/reearth/reearth-flow/commit/67d6f990b622a3abe6e3ecbae8445ff3992a1b6b) | 34（TOML の実数は 37） |

```mermaid
gitGraph
  commit id: "4d1f598 件数31"
  branch czml-reader
  checkout czml-reader
  commit id: "508ae5e 件数34"
  checkout main
  commit id: "ac30962 件数33"
  commit id: "170fc0d 件数34"
  commit id: "0e3d169 件数34"
  checkout czml-reader
  merge main id: "67d6f99 件数34 実数37"
```

図は、マージ `67d6f990b` の base・ours・theirs の関係だけを残した簡略図である。
実際には、ブランチ側の 31 → 34 は [`d8c7cafab`](https://github.com/reearth/reearth-flow/commit/d8c7cafaba1876f59c481934f8af2b998f620e6b) で入っており、`4d1f59872` の取り込みより前である。
main 側の 3 つのコミットは [`ac30962a1`](https://github.com/reearth/reearth-flow/commit/ac30962a104344ce966894e9e6d6166e4b1f24bb)（#2478）、[`170fc0df3`](https://github.com/reearth/reearth-flow/commit/170fc0df32d6b32119f0ccda721d8f69acd958d0)（#2487）、`0e3d16931` である。

両側とも「31 → 34」というまったく同じ変更だったので、git はこれを衝突とみなさなかった。
マージ全体では `engine/Cargo.toml` と `engine/Cargo.lock` が衝突していたが、件数の行は衝突しなかった。
TOML と JSON は衝突せず、どちらも 37 件になった。

CI では、このマージの [`test-rs`](https://github.com/reearth/reearth-flow/actions/runs/35976169428/job/107557256134) が `every_code_has_registry_metadata` の件数の assert（`37` 対 `34`）で失敗した。
一方、[`validate-generated`](https://github.com/reearth/reearth-flow/actions/runs/35976169428/job/107557256223)（`check-schema`）は成功した。
JSON と TOML はそろっていたので、こちらには差分がなかった。
その後 [`0bf89d470`](https://github.com/reearth/reearth-flow/commit/0bf89d4702419985e9262cc4d253ddaf25750d34) で、手で 37 に直されている。
`67d6f990b` のテストが失敗することは、4 節で Docker 上でも確認した。

### パターン B: 衝突しても、どちらの選択肢も正解ではない

#2468 の最後のマージ [`4b4a78ab5`](https://github.com/reearth/reearth-flow/commit/4b4a78ab56fed6f33aff335849859055d95a253f) がこれに当たる。

| 立場 | コミット | 手書きの値 |
|---|---|---|
| base（前回取り込んだ main） | [`10742ad5a`](https://github.com/reearth/reearth-flow/commit/10742ad5a808c6205e71bc3a77cd888279fb43ae) | 34 |
| ours（ブランチ側、第1親。CZML のコードを3件追加） | [`56c0e0390`](https://github.com/reearth/reearth-flow/commit/56c0e0390686f81c254fbe86a953a469dddeed86) | 37 |
| theirs（main 側、第2親。[#2444](https://github.com/reearth/reearth-flow/pull/2444) で CZML のコードを2件追加） | [`eb206f83a`](https://github.com/reearth/reearth-flow/commit/eb206f83a1da7b7e72e54a1cea47de26f87a57a9) | 36 |
| マージ結果 | `4b4a78ab5` | 39 |

正しい値は `34 + 3 + 2 = 39` なので、衝突マーカーの両側（37 と 36）のどちらを選んでも間違いになる。
このマージは 39 で解決されており、#2468 を squash した [`3ed1f16e3`](https://github.com/reearth/reearth-flow/commit/3ed1f16e399b6997b146f6d25c4b57b829b25f84) も 39 である。
CI では、このマージの [`validate-generated`](https://github.com/reearth/reearth-flow/actions/runs/36512673098/job/109228199874) と [`test-rs`](https://github.com/reearth/reearth-flow/actions/runs/36512673098/job/109228199968) がどちらも成功した。

このマージでは、件数の行のほかに `engine/schema/error-codes/czml.toml` と `engine/schema/error-codes.json` も衝突した（ほかに `engine/Cargo.toml` と `engine/Cargo.lock`）。
両側が同じ `czml.toml` の近い位置にコードを足したためで、issue が「関連する罠」として挙げているのはこの種類の衝突である。
どちらか片側を採ると、もう片側のコードが消える。
実際のマージ結果の JSON には、base の 34 件と両側が足した 5 件が、過不足なく入っている。

### 本質

TOML の各エントリや JSON の配列要素は、それぞれ別の行に並んだリストである。
そのため、離れた場所への追加は git がそのまま合わせてくれる（和集合になる）。
ただし、同じファイルの近い位置への追加は、パターン B の `czml.toml` のように衝突しうる。
件数はそれらをまとめた1つのスカラー値なので、コードを追加する PR は、全部この同じ1行を書き換えることになる。

### ローカルで気づきにくい理由

`cargo test -p <変更したクレート>` を流しても、diagnostics クレートのテストは実行されない。
それに、数字がずれていてもコンパイルは通る。
CI では、workspace 全体のテストを流す `test-rs` ジョブ（[`Makefile.toml:42-49`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/Makefile.toml#L42-L49) の `cargo test --workspace`）で見つかる。
手元でこのテストだけを狙うなら、`engine/` で次のように実行できる（4 節の 3 と 4 はこの形で確かめた）。

```bash
cargo test -p reearth-flow-diagnostics --lib every_code_has_registry_metadata
```

main の第一親の履歴では、手書きの件数と TOML の件数が食い違ったことはない（`3558c81ec` までで、lib.rs か TOML を触った 28 コミットを確認した）。
ずれが確かめられたのは、feature ブランチに main を取り込む途中である。
ただし、この 28 件からは、ブランチでどのくらいの頻度で壊れるかは言えない。

### そもそも何がまずいのか

#### マジックナンバーとは少し違う

`78` は、「意味の説明がない数字」という意味でのマジックナンバーではない。
メッセージ（`"update this count when adding registry codes"`）で、何の数字かははっきりしている。
そのため、定数に名前を付けるという定番の直し方は効かない。

```rust
const EXPECTED_ERROR_CODE_COUNT: usize = 78;
```

こうしても、手で管理する1行が別の場所に移るだけである。
コードを追加する PR がその1行を書き換え、マージでずれることは変わらない。

問題は、次の2つが重なっていることである。

1. 正本から計算できる値の写しを、人が手で管理している。
   コードの件数は、TOML（正本）の中にすでにある。
2. 15 ファイルにまたがる情報を、1つの数字にまとめている。
   そのため、どのブランチの変更も同じ行にぶつかる。

`error-codes.json` も正本からの写しをコミットしたものだが、こちらは問題になっていない。
ツールが生成するので、ずれても再生成すれば直る。
リストなので、別々の場所への追加は git がそのまま合わせてくれる。
生成物をコミットすること自体が悪いのではなく、手で計算した集計値が悪い。

#### TOML から数えればよいのか

テストの左辺 `ErrorCode::ALL.len()` は、すでに TOML から自動で決まる値である（2-6 節）。
このテストは、「自動で決まる値」と「手で書いた値」を比べている。

| 右辺 | 比べているもの | 結果 |
|---|---|---|
| 手で書いた `78`（現状） | 自動で決まる値と、固定の値 | コードを足すたびに必ず落ちる |
| TOML から数えた値（issue の案2） | `ALL` と同じ入力から出した、自動の値同士 | 今の `build.rs` のように同じエントリから数えるなら、必ず通る |

どちらにしても、件数を見張る意味は薄い。
数字の決め方を直すのではなく、assert そのものを消すのが正解になる（6 節の案1）。
数え方を工夫した場合に何が拾えるかは、6 節の案2 に書いた。

#### テストに手で書いてよい値、書くべきでない値

テストの期待値を手で書くこと自体は、普通のことである。
同じファイルの `known_code_matches_registry_entry`（[`lib.rs:49-55`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/lib.rs#L49-L55)）も、値を手で書いている。

```rust
let code = ErrorCode::GltfZeroFaceSolid;
assert_eq!(code.as_str(), "gltf.zero_face_solid");
assert_eq!(code.category(), ErrorCategory::Geometry);
assert_eq!(code.default_disposition(), Disposition::WarnDrop);
```

こちらは、マージで壊れない。
違いは、書いている値の性質にある。

- 書いてよい値は、データが増えても変わらないものである。
  特定のコードの名前やカテゴリは、ほかのコードを追加しても変わらない。
  コードの名前は、追記のみのルール（6 節）で変えないことになっている。
- 書くべきでない値は、データが増えるたびに変わるものである。
  登録されているコードの総数は、正しい変更をするたびに変わり、そのたびにテストが落ちる。

件数の assert は、データが増えるたびに変わって当然の値を、テストの期待値として固定している。

#### この assert が入った経緯

この assert は [#2270](https://github.com/reearth/reearth-flow/pull/2270)（[`99ec20213`](https://github.com/reearth/reearth-flow/commit/99ec20213cdfae3d826e5c98d7a03a8c655404d2)、2026-08-20）で、値 15 と今と同じメッセージで入った。
PR の本文、会話欄のコメント、このファイルへのレビューコメントのどれにも、件数を固定した理由は書かれていない。
意図は推測になるが、「コードを足したら、人が意識して数字を更新する」ための仕掛けと考えられる。

この形のテストは、Google Testing Blog が change-detector test と呼ぶものに近い。
その記事は、change-detector test を「本番コードへのどんな変更にも反応して壊れ、元のコードと変更後のコードのどちらの正しい振る舞いも検証しない」テストとして説明している（原文: "it breaks in response to any change to the production code, without verifying correct behavior of either the original or modified production code"）。
記事が扱っているのは本番コードを写したテストで、ここで写しているのは TOML のデータである点が違う。
それでも、正しい変更のたびに機械的な修正を求めるという点は同じである。
件数の assert が見つけられるのは、2-7 節のように総数が変わる誤りだけである。
それに比べて、正しい追加のたびに落ちる回数が多すぎる。
しかも件数は、1件足して1件消すと変わらないので、仕掛けとしても不完全である。

## 4. Docker での検証結果

分析の主張のうち、実行して確かめられるものを Docker 上で確かめた。
環境は 7 節に書いた。
各行の「ログ」は、実行時に保存したログのファイル名（UTC 時刻とコミット）である。

| # | コミット | 実行したこと | 結果 | ログ |
|---|---|---|---|---|
| 1 | `3558c81ec` | `cargo test -p reearth-flow-diagnostics --locked` | 47 passed、0 failed | `20261119T171053Z-3558c81ec` |
| 2 | `3558c81ec` | cargo の JSON 出力から diagnostics の `OUT_DIR` を特定し、`error_codes.rs` を `rustfmt` で整形して数えた | enum のバリアントは 78 個、`ALL` に 78 個、`_ =>` の腕は 0 本 | `20261119T175033Z-3558c81ec` |
| 3 | `67d6f990b` | `cargo test -p reearth-flow-diagnostics --locked --lib every_code_has_registry_metadata` | FAILED（`left: 37` / `right: 34`） | `20261119T171235Z-67d6f990b` |
| 4 | `0bf89d470` | 3 と同じ | ok | `20261119T171241Z-0bf89d470` |
| 5 | `3558c81ec` | `cargo make check-schema` | 成功（差分なし） | `20261119T171252Z-3558c81ec` |
| 6 | `3558c81ec` に TOML を1件足した版（`80b96d755`） | `cargo make check-schema` | 失敗。差分は `engine/schema/error-codes.json` の1ファイルだけ | `20261119T171643Z-80b96d755` |

2 では、`cargo test -p reearth-flow-diagnostics --locked --no-run --message-format=json` が出す `build-script-executed` の `out_dir` から、このビルドで使われた生成ファイルを特定した。
生成ファイルの SHA-256 は `40dca44a4dd9c77a706fa1c69f008fdaf0da5421da87ffb926aa966fe5914af1` である。
最初は更新時刻で生成ファイルを選んでいた（`20261119T171212Z-3558c81ec`、結果は同じ）。
どのビルドの生成物かをはっきりさせるため、やり直した。

3 と 4 は、そのコミットの `rust-toolchain.toml` が指定する 1.93.1 ではなく、`RUSTUP_TOOLCHAIN=1.99.1` で流した。
1.93.1 では流していない。
同じ 1.99.1 で、件数を直す前のコミット（3）が失敗し、直した後のコミット（4）が通ることを確かめた。
3 の値は、CI の `test-rs` が出した値（3 節のパターン A）と同じである。

3 の失敗出力（`pretty_assertions` の差分表示）は次のとおりである。

```text
thread 'tests::every_code_has_registry_metadata' (913) panicked at runtime/diagnostics/src/lib.rs:42:9:
assertion failed: `(left == right)`: update this count when adding registry codes
Diff < left / right > :
<37
>34
```

6 で使った版は、`3558c81ec` の `engine/schema/error-codes/csv.toml` の末尾に次のエントリだけを足したコミットである。
`error-codes.json` と件数の assert は変えていない。
このコミットはローカルにだけ作り、どこにも push していない。

```toml
[[codes]]
code = "csv.devenv_probe"
category = "parse"
default_disposition = "warn_drop"
message = "probe entry to check that check-schema notices a stale error-codes.json"
help = "Not a real code. Added only in a local probe commit."
```

6 で `check-schema` が出した差分は次のとおりで、ほかのファイルには差分がなかった。
JSON はコード名でソートされているので、足したエントリは `csv.no_data_rows` の直前に入っている。
3 節の「本質」で書いたとおり、リストなら別々の場所への追加は行が重ならない。

```diff
diff --git a/engine/schema/error-codes.json b/engine/schema/error-codes.json
@@ -174,6 +174,13 @@
     "message": "wrote a feature as gen:GenericCityObject because its feature type names no CityGML class",
     "help": "Give the feature type as a class's qualified name, ... (omitted)"
   },
+  {
+    "code": "csv.devenv_probe",
+    "category": "parse",
+    "defaultDisposition": "warn_drop",
+    "message": "probe entry to check that check-schema notices a stale error-codes.json",
+    "help": "Not a real code. Added only in a local probe commit."
+  },
   {
     "code": "csv.no_data_rows",
     "category": "io",
```

## 5. issue 本文の事実確認

### 「`error-codes.json` は CI で一切チェックされていない」は誤り

issue を書いた時点（2026-09-29）でも、すでに誤りだった。

- CI の [`ci_engine.yml:109-124`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/.github/workflows/ci_engine.yml#L109-L124) にある `validate-generated` ジョブが、`cargo make check-schema` を実行している。
- その中で `schema-base` が JSON を再生成し（[`Makefile.toml:223`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/Makefile.toml#L223)）、`git diff` に差分があれば失敗させている（[`Makefile.toml:273-289`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/Makefile.toml#L273-L289)）。
- CI のタスクが今の `check-schema` になったのは [#2043](https://github.com/reearth/reearth-flow/pull/2043)（[`394171df9`](https://github.com/reearth/reearth-flow/commit/394171df920cbdf2fcbe7fa08f5703542da6627a)、2026-05-08）である。
  前身の `check-doc-action` を改名・再編したもので、「再生成して `git diff` を取る」仕組みはそれ以前から CI にあった。
- `schema-base` に JSON の生成が加わったのは [#2270](https://github.com/reearth/reearth-flow/pull/2270)（[`99ec20213`](https://github.com/reearth/reearth-flow/commit/99ec20213cdfae3d826e5c98d7a03a8c655404d2)、2026-08-20）で、issue の起票より前である。

実際に検出されることは、4 節の 5 と 6 で確かめた。
ただし検出できるのは、コミット済みの JSON と、TOML から再生成した JSON がずれている場合である（2-7 節）。

### 「workspace 全体を流さないと見えない」は言い過ぎ

自分が変えたクレートのテストだけでは見落とす、という点は正しい。
しかし、diagnostics クレートを指定すれば、workspace 全体を流さなくても見える（3 節「ローカルで気づきにくい理由」）。

### 「すぐ下のテストが網羅性を証明している」

実際は、同じテスト関数の中で assert より上にあるループのことである。
しかも 2-7 節のとおり、各 `match` の網羅性はコンパイラがすでに保証している。
一方、`ALL` に全コードが入っていることは、ループでは確かめられない。
ループは `ALL` の要素しか回らないからである。

### 補足: JSON を読んでいる場所

このリポジトリの中で `error-codes.json` を参照しているのは、`engine/Makefile.toml` と `engine/cli/src/schema_error_codes.rs` だけである。
`ui/` と `server/` からの参照は、`git grep` では見つからなかった。

## 6. 修正案の評価

issue は3つの案を挙げている。

- 案1（件数の assert を消す）：最も素直である。
  失うのは「件数が変わったら気づける」仕掛けだけである。
  その役目の一部はほかの経路でも果たされるが、条件がある（2-7 節）。
- 案2（ビルド時に件数を数える）：何と何を比べるかで、保証が変わる。
  - 今の `build.rs` のように、enum と `ALL` を作るのと同じエントリから件数を出すなら、比較は必ず成り立つ。
    案1 にコードを足しただけになる。
  - TOML を解析した直後の件数を別に記録し、最終的な `ALL` の長さと比べるなら、その間で起きた件数の変化（`ALL` の生成漏れなど）は拾える。
    ただし、ファイル列挙の段階で落ちたものは両方から同時に消えるので、拾えない。
- 案3（コミット済みの JSON と比べる）：「2つの穴を同時に塞ぐ」は言い過ぎである。
  JSON のずれは `check-schema` がすでに検出している。
  残る利点は、ローカルの `cargo test` で CI より早く気づけることである。
  - 件数だけを比べるなら、同数の入れ替えは見逃す。
    コード名の集合を比べれば、欠けたコードと余分なコードを検出できる。
  - どこで比べても、TOML から1件消して JSON も再生成した場合は、両方が同じように減るので拾えない（2-7 節）。
  - diagnostics のテストで比べる実装は難しくない。
    diagnostics の `[dev-dependencies]` にはすでに `serde_json` があり、`ErrorCategory` と `Disposition` も `Serialize` を実装している（[`types.rs:31-52`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/types.rs#L31-L52)）。
    5 つのフィールドすべてを比べられ、循環依存にもならない。
  - 代わりに、JSON の形（`defaultDisposition` という camelCase のキー、`help` が `None` なら省く、など）を、cli の [`schema_error_codes.rs:16-25`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/cli/src/schema_error_codes.rs#L16-L25) とテストの2か所で持つことになる。
    cli は diagnostics に依存しているので、diagnostics のテストから cli のコードは呼べない（逆向きの依存を足すと循環する）。
  - 二重管理を避けるには、2つの道がある。
    1つは、JSON を組み立てる処理を diagnostics 側に移すことである。
    もう1つは、比較を cli 側のテストに置くことである。
    今は [`schema_error_codes.rs:27-39`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/cli/src/schema_error_codes.rs#L27-L39) が JSON を組み立てて直接出力しているので、組み立てる部分を関数に切り出せば、cli のテストから呼べる。

理想を言えば、件数で代わりに見張るより、本当に守りたい不変条件を直接チェックするべきである。
[`action-standard.md` §9.1](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/dev-docs/action-standard.md?plain=1#L408-L413) には "Codes are append-only identifiers — deprecate, never rename." とある。
保存済みワークフローの `errorPolicy` は、コードを文字列で参照している。
もう存在しないコードを名指ししていると、実行の開始時に `DispositionPolicy::compile` が未知のコードとして拒否する（[`policy.rs:149-161`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/policy.rs#L149-L161)、[`policy.rs:205-207`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/diagnostics/src/policy.rs#L205-L207)）。
そのワークフローは、実行を始められない（[`orchestrator.rs:80-85`](https://github.com/reearth/reearth-flow/blob/3558c81ecaf43b3d51bd2cf548448317add1afb6/engine/runtime/runner/src/orchestrator.rs#L80-L85)）。
action-standard.md の原文は "fails to compile" と書いているが、これは Rust のコンパイルではなく、ポリシーを組み立てる `compile` のことである。
件数だと、1件足して1件消しても素通りしてしまう。
「PR のベース側にあるコードが、PR の結果に全部残っているか」を見るほうが筋がいい。
ただし、これは CI の設計にまで踏み込むので、#2507 の範囲は超える。

現実的には、まず案1 で小さい PR にし、追記のみのガードは別 issue として提案するのがいい。
差分が小さくてレビューしやすく、「JSON のずれはすでに CI が見ている」と根拠つきで説明できる。

## 7. 検証環境

再現できるように、Docker で隔離した環境で検証した。
ファイルはリポジトリには入れていない（`.git/info/exclude` で除外したローカルの `.devenv/` に置いた）ので、中身をここに載せる。

| 項目 | 値 |
|---|---|
| ベースイメージ | `rust:1.99.1-slim-trixie@sha256:f6c4a35d21dbb3c89d7a8d056c193e94fc09037f2b58dd858b09c39a47dd02d7`（upstream の `engine/containers/*/Dockerfile` と同じ系統） |
| Rust | rustc 1.99.1 (58cf8f9c3 2026-10-13)、cargo 1.99.1 |
| cargo-make | 0.37.24 |
| 主な apt パッケージ | clang 19、cmake 3.31.6、libproj-dev 9.6.0 |
| 検証イメージの ID | `sha256:f8550ad5cb5e0c7650e0a47648028a530c3f094a77b91d5187875ef9636ceeda` |

`proj-sys 0.27.0` は PROJ 9.6.2 以上を要求する。
Debian trixie の PROJ は 9.6.0 なので、この環境では PROJ をソースからビルドしている。
CI（Ubuntu 22.04）と upstream の Dockerfile でも同じ状況である。

検証の進め方は次のとおりである。

1. ホストのリポジトリを、コンテナに読み取り専用でマウントする。
2. コンテナの中で `git clone --shared` した作業ツリー（名前付きボリューム）を、指定したコミットに `git checkout --force` し、`git clean -ffdx` で余分なファイルを消す。
3. `engine/` でコマンドを実行し、出力をコミットとイメージ ID とともにログに残す。

コミットしていない変更はコンテナから見えないので、結果は必ずどれかのコミットに紐づく。
作業ツリーをボリュームに残すのは、変わっていないファイルの更新時刻を保ち、cargo が全クレートをビルドし直さないようにするためである。

<details>
<summary>Dockerfile</summary>

```dockerfile
# syntax=docker/dockerfile:1
#
# Local verification image for the reearth-flow engine.
# Not part of upstream: .devenv/ is excluded through .git/info/exclude.
#
# The base matches upstream engine/containers/*/Dockerfile and engine/rust-toolchain.toml
# (Rust 1.99.1 on Debian trixie), pinned by index digest resolved on 2026-11-20.
# apt packages are not version-pinned; the installed set is recorded in
# /usr/local/share/devenv/versions.txt so every run can report what it used.

ARG BASE_IMAGE=rust:1.99.1-slim-trixie@sha256:f6c4a35d21dbb3c89d7a8d056c193e94fc09037f2b58dd858b09c39a47dd02d7
FROM ${BASE_IMAGE}
ARG BASE_IMAGE

ARG DEBIAN_FRONTEND=noninteractive

# Native build dependencies:
# - cmake, clang, libclang-dev: ktx2-rw builds KTX-Software from source (as in CI's install-ktx-toolchain)
# - sqlite3, libsqlite3-dev, libtiff-dev: proj-sys 0.27 builds PROJ 9.6.2 from source when the
#   system PROJ is older (trixie ships 9.6.0)
# - libproj-dev, libssl-dev, pkg-config: as in upstream engine/containers/*/Dockerfile
# - libxml2-utils: xmllint, used by `cargo make check-citygml-schema`
# - git: run-in-container checks out the requested commit
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential cmake pkg-config clang libclang-dev \
      libssl-dev libsqlite3-dev sqlite3 libtiff-dev libproj-dev \
      libxml2-utils git curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

# ktx2-rw@0.2.4 reads this exact path before trying the network. Same tarball and checksum as CI.
ARG KTX_URL=https://github.com/KhronosGroup/KTX-Software/archive/refs/tags/v4.4.0.tar.gz
ARG KTX_SHA256=3585d76edcdcbe3a671479686f8c81c1c10339f419e4b02a9a6f19cc6e4e0612
RUN curl -fsSL --retry 5 --retry-all-errors -o /tmp/ktx-software-v4.4.0.tar.gz "${KTX_URL}" \
 && echo "${KTX_SHA256}  /tmp/ktx-software-v4.4.0.tar.gz" | sha256sum -c - \
 && chmod 0644 /tmp/ktx-software-v4.4.0.tar.gz

# Components listed in engine/rust-toolchain.toml, so rustup never needs the network at run time.
RUN rustup component add clippy rustfmt rust-src

ARG CARGO_MAKE_VERSION=0.37.24
RUN cargo install cargo-make --locked --version "${CARGO_MAKE_VERSION}" \
 && rm -rf /usr/local/cargo/registry /usr/local/cargo/git

# Non-root user with the host UID/GID, so nothing the container writes is root-owned.
ARG UID=1000
ARG GID=1000
RUN groupadd -o -g "${GID}" dev \
 && useradd -o -m -u "${UID}" -g "${GID}" -s /bin/bash dev \
 && mkdir -p /cache/cargo /cache/target /work \
 && chown "${UID}:${GID}" /cache/cargo /cache/target /work

RUN mkdir -p /usr/local/share/devenv \
 && { echo "base_image=${BASE_IMAGE}"; rustc --version; cargo --version; cargo make --version; \
      echo "--- dpkg"; dpkg-query -W -f='${Package}=${Version}\n'; } \
    > /usr/local/share/devenv/versions.txt

COPY --chmod=0755 run-in-container.sh /usr/local/bin/run-in-container

USER dev
# Registry and build output live in named volumes mounted at these paths (see verify.sh).
ENV CARGO_HOME=/cache/cargo \
    CARGO_TARGET_DIR=/cache/target
# /src is a read-only bind mount of the host repository.
RUN git config --global --add safe.directory /src
WORKDIR /work
```

</details>

<details>
<summary>コンテナ内で実行するスクリプト（run-in-container.sh）</summary>

```bash
#!/usr/bin/env bash
# Entry point inside the devenv container.
#
# Checks out VERIFY_SHA from the read-only repository mounted at /src into a worktree
# kept in a named volume, then runs the given command in engine/.
#
# The worktree persists between runs so files that did not change keep their mtimes
# and cargo does not rebuild every workspace crate. `checkout --force` plus
# `clean -ffdx` still leaves the tree exactly at VERIFY_SHA, with nothing left over
# from earlier runs.
set -euo pipefail

: "${VERIFY_SHA:?VERIFY_SHA must be set}"
repo=/work/reearth-flow

if [ ! -d "$repo/.git" ]; then
  # --shared borrows objects from /src through alternates instead of copying them.
  git clone --quiet --shared --no-checkout /src "$repo"
fi
cd "$repo"
git checkout --quiet --force --detach "$VERIFY_SHA"
git clean -ffdxq

echo "== devenv: commit $(git rev-parse HEAD)"
sed -n '1,4p' /usr/local/share/devenv/versions.txt | sed 's/^/== devenv: /'

cd engine
exec "$@"
```

</details>

## 8. 確認していないこと

- workspace 全体のテスト（`cargo make test-rs`）は、手元では流していない。
  CI の `test-rs` の結果とログは参照した（3 節）。
- 2-7 節の「`ALL` からだけ1件落ちた場合」「ファイルを読み飛ばした場合」は、コードを読んだうえでの推論である。
  欠落を仕込んだビルドは試していない。
- 4 節の 3 と 4 は、各コミットの `rust-toolchain.toml` が指定する 1.93.1 では流していない。
- CI の実機（Ubuntu 22.04 のランナー）では流していない。
  cargo-make の版は CI では固定されておらず、ここでは 0.37.24 に固定した。
- issue にあるほかの衝突例（「30 vs 34 → 36」「36 vs 39 → 41」）は、どのブランチで起きたものかを追っていない。

## 出典とクレジット

- コードの引用は [reearth/reearth-flow](https://github.com/reearth/reearth-flow)（Apache License 2.0）から行った。
  抜粋であり、省略した箇所は `// ...` で示した。
  それ以外の改変はしていない。
- 2-6 節の生成コードは、同リポジトリの `3558c81ec` をビルドして得たものを `rustfmt` で整形し、抜粋した。
- issue #2507 の内容は要約して紹介した。
  原文はリンク先を参照してほしい。
- change-detector test の説明は、Alex Eagle "Testing on the Toilet: Change-Detector Tests Considered Harmful"（Google Testing Blog、2015-01-27、<https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html>）から一文を原文のまま引用し、日本語に訳した。

この記事は AI の支援を受けて作成しました。
