---
title: "[Claude Code] 単体・結合・E2Eテストに使える公式ツールを、実際の出力付きで解説" # 記事のタイトル
emoji: "🧠" # アイキャッチとして使われる絵文字（1文字だけ）
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["claudecode", "claude", "playwright", "テスト", "初心者向け"] # タグ。["markdown", "rust", "aws"]のように指定する
published: true # 公開:true / 非公開:false
---

## 🌱 はじめに

Claude Code に「テストを書いて」と頼めば、テストコードは出てきます。
ただ、どんなケースが必要かを先に整理したり、足りないテストを見つけたりするには、専用のツールを使うほうが確実です。

この記事では、テストに使えるツールのうち、**Anthropic と Microsoft が公式に提供しているもの**だけを紹介します。個人やコミュニティが作ったプラグインは扱いません。
小さなサンプルアプリで実際に動かした出力も載せています。

:::message
この記事の内容は、2026 年 12 月 29 日時点の Claude Code v2.1.358 と Playwright 1.66.1 をもとにしています。
同じ依頼でも、出力は実行のたびに変わります。
:::

## 🌱 結論

| やりたいこと | 使うもの | 提供元 |
|---|---|---|
| テストの計画とケースの一覧を作る | `testing-strategy` | Anthropic |
| 足りないテストを見つける | `pr-test-analyzer` | Anthropic |
| E2E テストを計画から作る、壊れたら直す | Playwright Test Agents | Microsoft |
| 変更が意図どおりに動くか確かめる | `/verify` | Anthropic（組み込み） |

- テストケースの設計だけを行う組み込みコマンドはない。設計には `testing-strategy` を使う
- 結合テスト専用の公式ツールは、調べた範囲では見つからなかった。計画は `testing-strategy` で作り、コードは普通に依頼して書いてもらう
- 最初に試すなら `pr-test-analyzer` がおすすめ。今あるテストにそのまま使え、結果も短くて読みやすい

## 🌱 サンプルアプリ

題材は、合計金額と「離島かどうか」から送料を計算する小さな Web アプリです。

```js:src/shipping.js
/**
 * 送料を計算する
 * - 合計が 5,000 円未満なら 500 円、5,000 円以上なら無料
 * - 離島は、送料無料の場合でも 800 円を加算する
 * - 合計は 1 円以上の整数。それ以外はエラーにする
 */
export function calcShipping(total, isRemote = false) {
  if (!Number.isInteger(total) || total < 1) {
    throw new RangeError("合計は 1 円以上の整数で指定してください");
  }
  const base = total >= 5000 ? 0 : 500;
  return base + (isRemote ? 800 : 0);
}
```

ほかに、この関数を呼び出す API（`src/server.js`）と、入力画面（`src/index.html`）があります。

テストは、わざと 2 件だけにしました。どちらも成功しますが、5,000 円の境界も、離島も、エラーも確認していません。

```js:test/shipping.test.js
import { test } from "node:test";
import assert from "node:assert/strict";
import { calcShipping } from "../src/shipping.js";

test("3,000 円なら送料は 500 円", () => {
  assert.equal(calcShipping(3000), 500);
});

test("8,000 円なら送料は無料", () => {
  assert.equal(calcShipping(8000), 0);
});
```

## 🌱 テストの計画を作る: testing-strategy

`testing-strategy` は、Anthropic の `engineering` プラグインに入っているスキルです。
テストの種類ごとに、何を確認するかとケースの例をまとめた計画を作ります。

### インストール方法

ターミナルで次のコマンドを実行します。

```bash
claude plugin marketplace add anthropics/knowledge-work-plugins
claude plugin install engineering@knowledge-work-plugins
```

:::message
`engineering` には、Slack や GitHub など外部サービスの MCP サーバーの設定も含まれています。
使わないサーバーは、`/mcp` の画面で無効にできます。
:::

### 使ってみる

スキルの中身は短く、同値分割や境界値分析といった技法の名前は出てきません。使ってほしい技法と、表の列は、依頼に書きます。

```text
/engineering:testing-strategy src/shipping.js と src/server.js のテスト計画を日本語で作ってください。
単体・結合・E2E に分け、テストケースは「No / 観点 / 入力 / 期待結果」の表にしてください。
同値分割と境界値分析を使ってください。ファイルは変更しないでください。
```

単体 19 件、結合 12 件、E2E 5 件のケースが出てきました。それぞれ一部を抜粋します。

**単体テスト**

| No | 観点 | 入力 | 期待結果 |
|---|---|---|---|
| U-04 | 境界: 無料になる直前 | `4999` | 500 |
| U-05 | 境界: 無料になる値 | `5000` | 0 |
| U-08 | 境界: 無料でも離島加算あり | `5000, true` | 800 |
| U-10 | 境界: 有効範囲の直前 | `0` | RangeError |

**結合テスト**

| No | 観点 | 入力 | 期待結果 |
|---|---|---|---|
| I-03 | 離島フラグの受け渡し | `?total=5000&remote=true` | 200、`{"fee":800}` |
| I-06 | 同値: `total` なし | クエリなし | 400 |
| I-12 | 異常系: 不正な URL への耐性 | `GET //` の後に `GET /` | プロセスが落ちず、2 回目が 200（現状は失敗する見込み） |

**E2E テスト**

| No | 観点 | 入力 | 期待結果 |
|---|---|---|---|
| E-04 | エラーからの復帰 | `0` で計算後、`5000` に直して再計算 | エラー表示が「送料は 0 円です」に変わる |

良かった点は 2 つあります。

- **役割を分けている**: 境界値は単体で細かく確認し、結合と E2E は代表値だけにする、という方針が書かれていました。
- **計画の段階で不具合が見つかった**: I-12 は、私が気づいていなかった不具合です。実際に `GET //` を送ると、サーバーが停止しました。

「`1e3` のような指数表記を受け付けてよいか」など、仕様が決まっていない点も質問として挙がりました。
期待結果を決めるのは人の仕事なので、ここは自分で答えます。

### 計画からテストコードを書いてもらう

計画ができたら、コードは普通に依頼します。番号で範囲を指定すると、伝わりやすくなります。

```text
計画の U-03〜U-19 を test/shipping.test.js に追加して、npm test で確認して
```

件数が多いときは、組み込みの `/goal` が使えます。条件を満たすまで、Claude が作業を続けます。

```text
/goal npm test がすべて成功している。src/ のファイルは変更していない
```

「`src/` は変更しない」のような制約も書いておくと、テストを通すためにアプリ側のコードを変えられるのを防ぎやすくなります。

## 🌱 足りないテストを見つける: pr-test-analyzer

`pr-test-analyzer` は、テストが足りているかを調べるサブエージェントです。Anthropic の `pr-review-toolkit` プラグインに入っています。
行のカバレッジではなく、**壊れたときに気づけるか**を重視し、不足しているテストに 1〜10 の点数を付けます。

### インストール方法

```bash
claude plugin install pr-review-toolkit@claude-plugins-official
```

### 使ってみる

名前に「PR」と付いていますが、PR がなくても使えます。

```text
pr-test-analyzer サブエージェントを使って、src/shipping.js に対する
test/shipping.test.js のテストが足りているか確認してください。PR はありません。
結果は日本語で、重要度の点数も付けて示してください。ファイルは変更しないでください。
```

結果の抜粋です。

| 重要度 | 対象 | 見逃す不具合の例 | 追加したい入力 → 期待値 |
|---|---|---|---|
| 9 | 5,000 円の境界 | `>=` を `>` に間違え、5,000 円ちょうどで 500 円を請求する | `(4999)` → 500、`(5000)` → 0 |
| 9 | 送料無料時の離島加算 | 5,000 円以上で常に 0 円を返し、800 円を請求し漏らす | `(5000, true)` → 800 |
| 8 | 下限と入力エラー | 検証を丸ごと消しても既存テストは通る | `(0)`、`(-1)` → `RangeError`、`(1)` → 500 |
| 5 | 数値以外の型 | 文字列の `"3000"` を受け入れてしまう | `("3000")`、`(null)` → `RangeError` |

「どんな不具合を見逃すか」が具体的に書かれているので、追加するかどうかを判断しやすいです。

既存のテストには、「基準額を 4,000 円や 6,000 円に間違えても通る」という指摘もありました。
実際に基準額を 6,000 円に変えて `npm test` を実行すると、2 件とも成功しました。指摘のとおり、この間違いには気づけません。

PR を出す前なら、次のコマンドで変更したファイルのテストをまとめて確認できます。

```text
/pr-review-toolkit:review-pr tests
```

## 🌱 E2E テストを作る・直す: Playwright Test Agents

Playwright は、Microsoft が開発しているブラウザの自動操作ツールです。
Playwright Test Agents は、その Playwright に標準で付いている 3 つのエージェントで、Claude Code ではサブエージェントとして動きます。

| エージェント | 役割 | できるもの |
|---|---|---|
| planner | アプリを操作して、テスト計画を作る | `specs/` の Markdown |
| generator | 計画をテストコードにする | `tests/` の `.spec.ts` |
| healer | 失敗したテストを調べて直す | 修正されたテスト |

計画が Markdown で残るので、**コードになる前に人が確認できる**のが利点です。

### 準備

Playwright を入れます。

```bash
npm install -D @playwright/test
npx playwright install chromium
```

次に、設定ファイルを作ります。

```js:playwright.config.js
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./tests",
  use: { baseURL: "http://localhost:3000" },
  webServer: {
    command: "npm start",
    url: "http://localhost:3000",
  },
});
```

最後に、Claude Code 用のエージェントを追加します。

```bash
npx playwright init-agents --loop=claude
```

`.claude/agents/` に 3 つのエージェントが、`.mcp.json` にブラウザを操作するための MCP サーバーの設定が追加されます。
`tests/seed.spec.ts` もできるので、最初に開くページを書いておきます。エージェントは、このファイルを出発点にします。

```ts:tests/seed.spec.ts
import { test } from "@playwright/test";

test("seed", async ({ page }) => {
  await page.goto("/");
});
```

Claude Code を起動し直し、`.mcp.json` の MCP サーバーを使うか聞かれたら承認します。

:::message
- 設定ファイルより先に `init-agents` を実行すると、`seed.spec.ts` が `tests/` ではなくプロジェクトの直下に作られました。先に設定ファイルを用意するのがおすすめです。
- `webServer` に `reuseExistingServer: true` を付けると、同じポートで動いている**別のアプリ**につながることがあります。私は最初これに気づかず、違うアプリを開いたままテストが成功していました。
- `.mcp.json` の内容は、Windows とそれ以外で異なります。OS が混在するチームで共有するときは注意してください。
- Playwright を更新したら、`init-agents` をもう一度実行します。エージェントの定義を新しくするためです。
:::

### 計画を作る（planner）

```text
playwright-test-planner サブエージェントを使って、送料計算画面のテスト計画を日本語で作ってください。
シードは tests/seed.spec.ts です。計画は specs/shipping.md に保存してください。
シナリオは 5 個以内にしてください。
```

`specs/shipping.md` の一部です。

```md:specs/shipping.md
#### 1.2. 2. 離島の加算（送料無料の場合を含む）

**File:** `tests/shipping/remote-island.spec.ts`

**Steps:**
  1. 「離島」をチェックし、「合計金額（円）」に「4999」を入力して「計算する」をクリックする
    - expect: 「送料は 1300 円です」と表示される
  2. 「5000」を入力して「計算する」をクリックする
    - expect: 「送料は 800 円です」と表示される
  3. 「離島」のチェックを外して「計算する」をクリックする
    - expect: 「送料は 0 円です」と表示される
```

実際に画面を操作して計画を作るので、コードを読むだけでは気づきにくい点も見つかります。
今回は、「金額を変えても、計算し直すまで前の結果が残る」という指摘がありました。

### テストコードにする（generator）

```text
playwright-test-generator サブエージェントを使って、
specs/shipping.md の「2. 離島の加算」だけをテストコードにしてください。
```

できあがったテストです。計画の手順が、そのままコメントになっています。

```ts:tests/shipping/remote-island.spec.ts
// spec: specs/shipping.md
// seed: tests/seed.spec.ts

import { test, expect } from "@playwright/test";

test.describe("送料の計算", () => {
  test("離島の加算（送料無料の場合を含む）", async ({ page }) => {
    await page.goto("/");

    const amount = page.getByRole("textbox", { name: "合計金額（円）" });
    const remoteIsland = page.getByRole("checkbox", { name: "離島" });
    const calculate = page.getByRole("button", { name: "計算する" });
    const result = page.getByRole("status");

    // 1. 「離島」をチェックし、「合計金額（円）」に「4999」を入力して「計算する」をクリックする
    await remoteIsland.check();
    await amount.fill("4999");
    await calculate.click();
    await expect(result).toHaveText("送料は 1300 円です");

    // 2. 「5000」を入力して「計算する」をクリックする
    await amount.fill("5000");
    await calculate.click();
    await expect(result).toHaveText("送料は 800 円です");

    // 3. 「離島」のチェックを外して「計算する」をクリックする
    await remoteIsland.uncheck();
    await calculate.click();
    await expect(result).toHaveText("送料は 0 円です");
  });
});
```

`npx playwright test` を実行すると、修正なしで成功しました。

### 壊れたテストを直す（healer）

画面のボタン名を「計算する」から「送料を調べる」に変え、別に用意したテストをわざと失敗させてから依頼しました。

```text
playwright-test-healer サブエージェントを使って、
失敗している tests/shipping.spec.ts を直してください。
```

変更されたのは、ボタン名の 1 行だけです。

```diff ts:tests/shipping.spec.ts
-  await page.getByRole("button", { name: "計算する" }).click();
+  await page.getByRole("button", { name: "送料を調べる" }).click();
```

:::message alert
healer が直すのは、アプリではなく**テスト**です。エージェントの定義には「期待値の修正」も作業として書かれています。
アプリの不具合に合わせてテストが書き換えられると、不具合を見逃します。また、機能が壊れていると判断したテストは、スキップされることがあります。
期待値の変更やスキップがないか、差分を必ず確認してください。
:::

## 🌱 動かして確かめる: /verify

`/verify` は、アプリをビルドして動かし、変更が意図どおりかを確かめる組み込みのスキルです。インストールは要りません。

送料が 0 円のときに「送料は無料です」と表示する変更を加えて、試しました。

```text
/verify 送料が 0 円のとき、画面に「送料は無料です」と表示されること
```

Claude がアプリを起動し、ブラウザで入力と表示を確かめました。結果の抜粋です。

| 合計金額 | 離島 | 画面の表示 | 判定 |
|---|---|---|---|
| 5000 | なし | 送料は無料です | OK |
| 4999 | なし | 送料は 500 円です | OK |
| 5000 | あり | 送料は 800 円です | OK |
| 0 / 空欄 / abc | なし | 合計は 1 円以上の整数で指定してください | OK |

頼んだ「0 円のとき」だけでなく、変更の影響を受けそうな表示も確認しています。

ただし、`/verify` は**その場の確認**で、テストコードは残りません。
今回の結果にも、「画面表示を確認するテストがないので、今後の変更で表示が崩れても自動では検知できない」と書かれていました。繰り返し確認したい内容は、テストコードにします。

データベースや環境変数の準備が必要なアプリでは、先に `/run-skill-generator` を実行しておくと安定します。起動の手順がスキルとして保存され、`/verify` がそのとおりに起動できるようになります。

## 🌱 そのほかの公式ツール

ブラウザを操作する公式ツールは、ほかにもあります。
この 4 つは今回動かしておらず、公式の説明をもとにまとめました。

| ツール | 提供元 | 向いている場面 |
|---|---|---|
| Claude in Chrome | Anthropic | ログイン済みの Chrome で、画面やコンソールのログを確認する |
| `webapp-testing` | Anthropic | Python の Playwright で、ローカルの Web アプリを確認する |
| Playwright CLI | Microsoft | トークンの消費を抑えながら、ブラウザを操作させる |
| Playwright MCP | Microsoft | ブラウザの状態を保ったまま、画面を探索しながら調べる |

Playwright CLI と Playwright MCP で迷ったら、CLI が候補になります。Microsoft は、Claude Code のようなコーディングエージェントには CLI のほうが合うと説明しています。

## 🌱 使い分けの流れ

新しい機能を作るときは、次の順に使うと無駄がありません。

1. `testing-strategy` で計画を作り、仕様があいまいな点を決める
2. 単体テストと結合テストを、計画の番号で依頼して書いてもらう
3. `pr-test-analyzer` で、足りないテストを確認する
4. 重要な画面の流れだけ、Playwright Test Agents で E2E テストにする
5. コミットの前に `/verify` で動きを確かめる

すべてを使う必要はありません。画面のないライブラリなら 1〜3 だけ、小さな修正なら 5 だけでも十分です。

## 🌱 注意点

- **期待結果は人が確認する**: Claude は、仕様に書かれていないことを今のコードの動きから推測します。コードが間違っていれば、期待結果も間違います。
- **件数を絞って頼む**: 範囲を指定しないとケースが増え、確認が大変になります。「5 個以内」「7 点以上だけ」のように伝えます。
- **使用量が増える**: サブエージェントやブラウザの操作は、普通の依頼より多くのトークンを使います。E2E は重要な流れに絞ります。

## 🌱 まとめ

- テストケースの設計には、組み込みコマンドではなく `testing-strategy` を使う
- 今あるテストの不足は、`pr-test-analyzer` が具体的な不具合の例と点数付きで教えてくれる
- E2E テストは、Playwright Test Agents で計画・作成・修復まで進められる
- `/verify` はその場の確認。繰り返し確認したいことはテストコードに残す
- 期待結果が正しいかどうかは、最後に人が判断する

Claude Code が書いたテストをどこまで信頼できるかは、次の記事で検証しています。

https://zenn.dev/aew2sbee/articles/claude-code-ai-testing

## 🌱 参考

https://code.claude.com/docs/ja/commands

https://code.claude.com/docs/ja/skills

https://code.claude.com/docs/ja/goal

https://code.claude.com/docs/ja/chrome

https://github.com/anthropics/knowledge-work-plugins/tree/main/engineering

https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit

https://github.com/anthropics/skills/tree/main/skills/webapp-testing

https://playwright.dev/docs/test-agents

https://github.com/microsoft/playwright-cli

https://github.com/microsoft/playwright-mcp
