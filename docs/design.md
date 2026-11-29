# MCP認可チェッカー 設計（MVP / P1）

- 状態：未決事項を決定済み（2026-11-29）。実装に進める
- 前提：[要求事項](requirements.md)。チェックの ID（A01〜A12）は要求事項に合わせる
- 対象の仕様：MCP 2026-07-28 版の Authorization（`basic/authorization/` の4ページ）。仕様のリポジトリ（modelcontextprotocol/modelcontextprotocol）の `docs/specification/2026-07-28/` を読んで確認した

この設計書は、最初のリリースに入れる P1 の8項目（A01〜A05、A10〜A12）を作るためのもの。P2（A06〜A09）は、あとから足せる形だけ決めておく。

## 1. 仕様を読み直して、要求事項から変えたいこと

仕様の原文と比べると、要求事項の書き方のままでは誤判定になる項目がある。次のように変える。要求事項の本文（`docs/requirements.md`）も、この節に合わせて直した（2026-11-29）。

| ID | 要求事項の書き方 | 仕様の原文 | 変更案 |
| --- | --- | --- | --- |
| A02 | ヘッダーに `resource_metadata` がなければ不合格（中） | ヘッダーと well-known の**どちらか一方**を実装すれば MUST を満たす（Authorization Server Discovery §Protected Resource Metadata Discovery Requirements） | ヘッダーがなく、well-known で取れれば「警告」。どちらでも取れないときの不合格は A03 が出す。A02 と A03 が同じ原因で二重に不合格にならないようにする |
| A11 | 401 以外、または `error="invalid_token"` がなければ不合格（高） | 401 は MUST（Token Handling）。`error` の値は RFC 6750 §3.1 で SHOULD | 2つに分ける。401 以外は「不合格・高」、401 だが `error="invalid_token"` がないときは「警告・中」 |
| A12 | スコープ不足時の作法（`scope` を含む） | スコープ不足（403 `insufficient_scope`）を確かめるには、本物のトークンが要る。トークンを受け取らない MVP では見られない。外から見られるのは、401 の challenge の `scope`（Scope Selection Strategy、SHOULD）だけ | MVP では「401 の `WWW-Authenticate` に `scope` を含む」を確かめ、ない場合は「警告・中」。`scope` に `offline_access` があれば、これも警告（Refresh Tokens、SHOULD NOT）。403 のほうは将来の動的検査（B）に回す |
| A05 | スキーム、ホスト、パスが違えば不合格 | 大文字のスキームとホストも受け入れるのが SHOULD。末尾のスラッシュは付けないのが SHOULD（Canonical Server URI）。RFC 9728 §3.3 では、`resource` は取得に使った URL と**同一**であることが MUST | 完全一致なら合格。違いがスキームやホストの大文字小文字か、末尾のスラッシュだけなら「警告」。それ以外の違いは「不合格」 |
| A01 | 未認証のリクエストを送る | 2026-07-28 版で `initialize` がなくなった（changelog の Major changes 2）。どのリクエストにも認可が要る | 最初のリクエストは `server/discover`（MUST で実装される、副作用のない RPC）。詳しくは §4.1 |

## 2. 全体の構成

```
src/
  cli.ts              引数を読み、runner を呼び、出力し、終了コードを決める
  runner.ts           チェックを依存の順に実行し、結果を集める
  http/
    client.ts         HTTP の窓口（回数の上限、リダイレクト、タイムアウト、記録）
    www-authenticate.ts  WWW-Authenticate の解析（RFC 9110 §11.6.1）
    url.ts            正規の URI の比較、well-known の URL の組み立て、localhost の判定
  facts.ts            チェックの間で共有する「取得した事実」（使い回して、同じリクエストを2度送らない）
  checks/
    a01-unauthenticated-401.ts
    a02-www-authenticate-resource-metadata.ts
    ...               1項目に1ファイル
  spec/
    2026-07-28.ts     この版で実行するチェックと、仕様の節への URL
    2025-11-25.ts
  remediation/
    en.json, ja.json  なぜ問題か・どう直すか（チェックと別に管理する）
    vendors/          Auth0、Keycloak、Entra ID 向けの設定手順（en/ja）
  detect-vendor.ts    issuer の URL から認可サーバーの製品を推定する
  report/
    text.ts, json.ts
```

方針

- **チェックは HTTP を直接叩かない。** `facts` に「この URL の応答をくれ」と頼む。`facts` が一度取った応答を覚えているので、A01・A02・A12 が同じ 401 応答を見ても、リクエストは1件で済む。上限の 20 件を守りやすく、テストもしやすい
- **チェックは純粋な判定に近づける。** 入力は `facts`、出力は `CheckResult`。将来の SaaS からも同じモジュールを呼べる
- **実行時の依存はなし**を目指す。HTTP は Node の `fetch`、引数は `node:util` の `parseArgs`、色は ANSI のエスケープ文字を自分で付ける。開発時だけ `typescript` と `vitest` を使う

## 3. 型

```ts
type Status = "pass" | "warn" | "fail" | "inconclusive";
type Severity = "high" | "medium";          // 仕様の MUST 違反が high、SHOULD 違反が medium

interface CheckResult {
  id: string;                    // "A01"
  status: Status;
  severity: Severity;            // その項目で起きうる最も重い違反の重大度。合格でも付ける
  title: string;                 // remediation から引く（言語ごと）
  specRef: string;               // 仕様の節の URL（版ごと）
  reason: string;                // なぜこの判定か（取得した値を含めた1〜2文）
  evidence: Record<string, unknown>; // 実際に取得した値（JSON 出力にそのまま出す）
  remediation?: {                // warn と fail のときだけ
    why: string;
    how: string;
    vendor?: { name: "auth0" | "keycloak" | "entra"; how: string };
  };
  dependsOn?: string;            // inconclusive の理由になった項目
}

interface Check {
  id: string;
  severity: Severity;
  dependsOn: string[];           // 先に必要な項目。どれかが pass/warn でなければ inconclusive
  run(facts: Facts, ctx: Context): Promise<Omit<CheckResult, "title" | "remediation">>;
}
```

`warn` は、SHOULD 違反と、「MUST は満たすが、クライアントによっては困る」ものに使う。チェックが `severity: high` でも、結果が `warn` になることがある（例：A05 で大文字小文字だけが違う）。

## 4. 各チェックの判定（P1）

ここでの「対象 URL」は、利用者が渡した MCP のエンドポイントの URL。

### 4.1 最初のリクエスト（A01・A02・A12 で共有）

2026-07-28 版での送り方：

```http
POST <対象 URL>
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: server/discover
User-Agent: mcp-authz-check/<version> (+https://github.com/mstysk/mcp-authz-check)

{"jsonrpc":"2.0","id":"mcp-authz-check-1","method":"server/discover","params":{"_meta":{
  "io.modelcontextprotocol/protocolVersion":"2026-07-28",
  "io.modelcontextprotocol/clientInfo":{"name":"mcp-authz-check","version":"<version>"},
  "io.modelcontextprotocol/clientCapabilities":{}}}}
```

- `server/discover` は、どの版のサーバーにも害がない。仕様では、認可はどのリクエストにも要る（Token Requirements「authorization MUST be included in every HTTP request」）
- ただ、`server/discover` だけ認可なしで答えるサーバーはありうる。2xx が返ったら、`tools/list` を同じ形で1回だけ送る（一覧を取るだけで、ツールは実行しない）。それも 2xx なら A01 は不合格。`tools/list` が 401 なら A01 は合格にして、「`server/discover` は認可なしで答える」と reason に書く。以後の A02・A12 は、その 401 応答を使う
- 2025-11-25 版（`--spec-version 2025-11-25`）では `initialize` を送る。版ごとの送り方は `spec/<版>.ts` に置く
- 応答の本文は 4KB まで読んで捨てる。SSE（`text/event-stream`）の場合は、ヘッダーを受け取ったら接続を切る

### 4.2 判定の表

| ID | 依存 | 合格 | 警告 | 不合格 | 判定不能 |
| --- | --- | --- | --- | --- | --- |
| A01 | なし | 401 | — | 2xx（認可なしで動く）、403、その他の 4xx・5xx | 接続できない、タイムアウト（終了コード 2 にする） |
| A02 | A01 | 401 に `Bearer` の challenge があり、`resource_metadata` が絶対 URL | `resource_metadata` がない（well-known で取れる場合。取れなければ A03 が不合格になる） | `WWW-Authenticate` 自体がない、`Bearer` の challenge がない、`resource_metadata` が URL として読めない | A01 が 401 でない |
| A03 | A01 | 次の順で最初に取れた文書が、JSON のオブジェクト：① ヘッダーの URL ② パスを入れた well-known ③ ルートの well-known（§4.3） | 取れたが `Content-Type` が `application/json` でない | どこからも取れない。または、ヘッダーに URL があるのに、そこから取れない（クライアントはヘッダーがあれば well-known を試さないので） | A01 が 401 でない |
| A04 | A03 | `authorization_servers` が空でない配列で、要素がすべて絶対 URL の文字列 | — | ない、空、配列でない、URL として読めない要素がある | A03 が不合格 |
| A05 | A03 | `resource` が比べる相手と完全に一致（§4.4） | 違いがスキームやホストの大文字小文字か、末尾のスラッシュだけ | `resource` がない。またはスキーム、ホスト、ポート、パスが違う。またはフラグメントがある | A03 が不合格 |
| A10 | なし（取れたものだけを見る） | 見た URL がすべて `https`（localhost を除く） | — | `http` のものがある。localhost は `localhost`、`*.localhost`、`127.0.0.0/8`、`[::1]` | — |
| A11 | A01 | でたらめなトークンで 401、`error="invalid_token"` あり | 401 だが `error="invalid_token"` がない | 2xx（でたらめなトークンを受け入れた）、401 以外 | A01 が 401 でない |
| A12 | A01 | 401 の Bearer の challenge に `scope` があり、`offline_access` を含まない | `scope` がない。または `offline_access` を含む | — | A01 が 401 でない |

A10 が見る URL：対象 URL、`resource_metadata`、取得した PRM の URL、`resource`、`authorization_servers` の各要素、リダイレクト先のすべて。P2 では、認可サーバーのメタデータにあるエンドポイント（`authorization_endpoint`、`token_endpoint` など）も加える。

A11 で送るトークンは `mcp-authz-check-invalid-<ランダムな16進数32桁>`。JWT の形にはしない（JWT の解析器の脆弱性を突く入力にならないように）。

A03 と A04 で取ったメタデータは、`scopes_supported` などの値も `evidence` に入れる。

### 4.3 well-known の URL の組み立て

仕様（Authorization Server Discovery §Protected Resource Metadata Discovery Requirements）の順に試す。

- 対象 URL が `https://example.com/public/mcp` なら：
  1. `https://example.com/.well-known/oauth-protected-resource/public/mcp`
  2. `https://example.com/.well-known/oauth-protected-resource`
- 対象 URL のパスが空か `/` なら、2 だけ
- クエリは捨てる。末尾のスラッシュは、パスに入れるときに取る

ヘッダーに `resource_metadata` があり、そこから取れたときは、well-known は試さない（リクエストを減らすため）。`--verbose` でも試さない。

### 4.4 A05 で比べる相手

RFC 9728 §3.3 に従う。

- ヘッダーの URL から取った場合：対象 URL（クライアントがリクエストに使った URL）
- well-known から取った場合：well-known の URL から `/.well-known/oauth-protected-resource` を取り除いて戻した URL。ルートの well-known で取れたときはオリジンだけになるので、対象 URL にパスがあれば、それも合わせて見せる（不合格にはしない。`resource` がオリジンを指す設計もありうるため）

比べ方：スキームとホストは小文字にしてから比べ、それで一致し、元の文字列では違うなら「警告」。既定のポート（https の 443）は省いて比べる。末尾のスラッシュだけの違いは「警告」。

## 5. HTTP の窓口

- 1回の実行で 20 リクエストまで。超えそうになったら、それ以後のチェックは「判定不能」（理由：上限に達した）
- リダイレクトは自分で追う（`redirect: "manual"`）。1つの取得につき 5 回まで。`https` から `http` へのリダイレクトは追わずに記録する（A10 で不合格になる）
- タイムアウトはリクエストごとに 5 秒（`--timeout <ms>` で変えられる）
- 送るのは、§4.1 の POST と、メタデータの GET だけ。DELETE などは送らない
- 送ったリクエストと受け取ったレスポンス（ステータス、ヘッダー、本文の先頭 2KB）を記録し、`--verbose` で表示する。A11 で送ったでたらめなトークンは、表示するときに伏せない（本物ではないため）。将来トークンを受け取るようになったら、表示で伏せる

P1 のリクエスト数：最初のリクエスト 1〜2 件、PRM 1〜3 件、A11 1 件。リダイレクトを含めても、普通は 10 件以内。P2 は、認可サーバーごとに最大 3 件、認可サーバーは先頭の 2 つまでにする。

## 6. 直し方と製品の判別

- `remediation/en.json` と `ja.json` に、項目ごとの `title`、`why`、`how` を置く。結果の種類（例：A11 の「401 以外」と「`error` がない」）ごとに文を分けられるように、キーは `A11.not_401`、`A11.missing_error` のようにする。テストで、en と ja のキーがそろっていることを確かめる
- 製品の判別（`authorization_servers` の先頭の issuer から）：
  - Auth0：ホストが `*.auth0.com`（独自ドメインは判別できない）
  - Keycloak：パスが `/realms/<名前>` か `/auth/realms/<名前>`
  - Entra ID：ホストが `login.microsoftonline.com`（`/v2.0` などを含む）
  - 判別できなければ、一般的な直し方だけを出す
- 製品向けの手順は `remediation/vendors/<製品>.<言語>.json` に置く。手順は、それぞれの製品の公式ドキュメントで確かめてから書く。書けた項目から増やす（最初は A04・A05・A11 から）

## 7. 出力

標準出力（人が読む形式）の例：

```
mcp-authz-check 0.1.0 — https://example.com/mcp (MCP spec 2026-07-28)

  PASS  A01  Unauthenticated request returns 401
  WARN  A02  WWW-Authenticate has no resource_metadata
             Clients fall back to well-known URIs, which works here, but ...
             Fix: add resource_metadata="https://example.com/.well-known/..." to ...
  FAIL  A05  resource does not match the server URI           [high]
             resource="https://example.com" but requested "https://example.com/mcp"
             Fix: ...
             Spec: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization#canonical-server-uri
  SKIP  ...  (inconclusive: A03 failed)

6 passed, 1 warning, 1 failed, 0 inconclusive
```

- 色は、合格が緑、警告が黄、不合格が赤、判定不能が灰色。`--no-color`、`NO_COLOR` 環境変数、出力先が端末でないときは色を付けない
- `--format json` の形：

```json
{
  "tool": { "name": "mcp-authz-check", "version": "0.1.0" },
  "target": "https://example.com/mcp",
  "specVersion": "2026-07-28",
  "startedAt": "2026-11-29T10:00:00Z",
  "summary": { "pass": 6, "warn": 1, "fail": 1, "inconclusive": 0 },
  "results": [ { "id": "A05", "status": "fail", "severity": "high", "...": "CheckResult の項目" } ],
  "requests": [ "--verbose のときだけ" ]
}
```

- JSON の形は、出力に `schemaVersion: 1` を入れて固定する。変えるときは数字を上げる

終了コード：

| コード | 条件 |
| --- | --- |
| 0 | 不合格がない（`--fail-on warning` のときは、警告もない） |
| 1 | 不合格がある（`--fail-on warning` のときは、警告もこちら） |
| 2 | 引数が正しくない。対象に接続できない（A01 が判定不能） |

判定不能が残っても、それだけでは 1 にしない。前の項目の不合格で 1 になっているはずなので。

## 8. テスト

- `node:http` でモックの MCP サーバーを作る。シナリオ（応答の組み合わせ）を引数で渡す。外部のネットワークには出ない
- 各チェックに、少なくとも合格の例と不合格の例を1つずつ。警告と判定不能がある項目は、それも
- 結合テスト：よくある実装の形をシナリオにする（全部正しい、PRM がない、`resource` にパスがない、でたらめなトークンを受け入れる、`server/discover` だけ公開、HTTPS から HTTP へリダイレクト）
- HTTPS は、テストでは `localhost` の HTTP で代用する（A10 の localhost の例外に入る）。A10 の不合格は、`facts` に `http://example.com` の URL を入れて確かめる
- リクエストの上限とリダイレクトの上限も、テストで確かめる

## 9. 技術的なこと

- Node.js 22 以上（`fetch`、`parseArgs` が安定して使える）。ESM。`tsc` で `dist/` に出し、`package.json` の `bin` で `mcp-authz-check` にする
- 開発時の依存：`typescript`、`vitest`、`@types/node`。lint は入れない（必要になったら入れる）
- GitHub Actions：push と PR で、型の確認とテスト（Node 22 と 24）
- README に、GitHub Actions で使う例を書く（要求事項の CI 連携）

## 10. 作る順番

1. 土台：`package.json`、`tsconfig`、vitest、CLI の入口、型、`facts`、HTTP の窓口、モックサーバー
2. A01、A02、A12（同じ 401 応答を見る）
3. A03、A04、A05（PRM）
4. A11、A10
5. 出力（text、JSON、`--verbose`、色）、終了コード、`--lang ja`
6. 製品の判別と、製品向けの手順（Auth0、Keycloak、Entra ID）
7. 公開されているリモート MCP サーバーで試す（誤判定がないか。サーバー名の扱いは要求事項の未決事項のとおり、まだ決めない）

## 11. 未決事項

- [x] §1 の変更案を要求事項に反映してよいか → 反映する（2026-11-29）
- [x] `--spec-version` で 2025-11-25 版も最初から対応するか → 最初から対応する。2025-06-18 以前は対応しない（2026-11-29）
- [x] A05 で、ルートの well-known から取れたのに `resource` がオリジンだけのとき → 合格にして、事実を reason に書く（2026-11-29）
- [x] `server/discover` が 2xx のとき `tools/list` を送るのは「ツールを呼ばない」の範囲内か → 範囲内とする（一覧の取得だけで、ツールは実行しない）（2026-11-29）
