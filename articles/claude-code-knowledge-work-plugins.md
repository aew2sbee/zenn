---
title: "[Claude Code] 開発・デザイン向けの公式プラグイン4つを、実際の出力付きで解説" # 記事のタイトル
emoji: "🧠" # アイキャッチとして使われる絵文字（1文字だけ）
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["claudecode", "claude", "ai", "デザイン", "初心者向け"] # タグ。["markdown", "rust", "aws"]のように指定する
published: false # 公開:true / 非公開:false
---

## 🌱 はじめに

Anthropic は、職種ごとの作業手順をまとめたプラグインを `knowledge-work-plugins` というリポジトリで公開しています。
営業や法務など幅広い職種のものがありますが、この記事では、プロダクト開発に関わる次の 4 つに絞って紹介します。

- `engineering`（開発）
- `design`（デザイン）
- `product-management`（企画）
- `data`（データ分析）

小さなサンプルアプリを題材に、4 つを順番に使った実際の出力も載せています。

https://github.com/anthropics/knowledge-work-plugins

:::message
この記事の内容は、2026 年 12 月 29 日時点の Claude Code v2.1.358 と、リポジトリのコミット `cda82fc` をもとにしています。
同じ依頼でも、出力は実行のたびに変わります。
:::

## 🌱 結論

| やりたいこと | プラグイン | 最初に試すスキル |
|---|---|---|
| 設計の記録、コードレビュー、デプロイ前の確認 | `engineering` | `deploy-checklist` |
| 画面の改善点やアクセシビリティの確認 | `design` | `accessibility-review` |
| 仕様書、ロードマップ、スプリント計画の作成 | `product-management` | `write-spec` |
| データの集計、SQL の作成、グラフ化 | `data` | `analyze` |

- どれも、外部サービスにつながなくても使える
- 最初に 1 つだけ試すなら `design` がおすすめ。HTML を渡すだけで、自分では気づきにくい画面の問題が見つかる
- 4 つすべてを有効にすると、セッションごとに約 3,500 トークンが増える。必要なものだけ入れる

## 🌱 4 つのプラグインの違い

| プラグイン | バージョン | スキル | MCP サーバーの設定 | 常に使うトークン |
|---|---|---|---|---|
| `engineering` | 1.2.1 | 10 個 | 10 個 | 約 870 |
| `design` | 1.2.0 | 7 個 | 9 個 | 約 620 |
| `product-management` | 1.2.0 | 9 個 | 16 個 | 約 850 |
| `data` | 1.1.1 | 10 個 | 8 個 | 約 1,130 |

「常に使うトークン」は、スキルを呼び出さなくても毎回読み込まれる量です。`claude plugin details <プラグイン名>` で確認できる目安の値で、MCP サーバーの分は含まれていません。

中身は、ほとんどが Markdown で書かれた手順書です。
Claude に新しい能力が加わるというより、**確認する観点と出力の形がそろう**と考えると分かりやすいです。

## 🌱 インストール方法

ターミナルで、配布元（マーケットプレイス）を登録します。これは最初の 1 回だけです。

```bash
claude plugin marketplace add anthropics/knowledge-work-plugins
```

続けて、使いたいプラグインだけをインストールします。

```bash
claude plugin install engineering@knowledge-work-plugins
claude plugin install design@knowledge-work-plugins
claude plugin install product-management@knowledge-work-plugins
claude plugin install data@knowledge-work-plugins
```

スキルは `/プラグイン名:スキル名` の形で呼び出します。普通の文章で頼んでも、内容に合えば Claude が自動で使います。

:::message alert
README に載っているコマンド名には、実際のスキル名と違うものがあります。次の表の名前で呼び出してください。

| README の表記 | 実際の呼び出し方 |
|---|---|
| `/review` | `/engineering:code-review` |
| `/incident` | `/engineering:incident-response` |
| `/critique` | `/design:design-critique` |
| `/handoff` | `/design:design-handoff` |
| `/accessibility` | `/design:accessibility-review` |
| `/validate` | `/data:validate-data` |
:::

## 🌱 サンプルの題材

題材は、送料を計算する小さな EC サイトです。合計が 5,000 円以上なら送料は無料、5,000 円未満なら 500 円かかります。離島は、どちらの場合も 800 円を加算します。

ここに「あと○円で送料無料」という表示を追加するまでを、次の順番で進めます。

1. `data` で、課題があるかをデータで確かめる
2. `product-management` で、仕様書にする
3. `design` で、今の画面の問題を見つける
4. `engineering` で、書いたコードをレビューする

:::message
データもコードも、この記事のために作ったものです。プラグインが気づけるかを見るため、わざと問題を入れています。
外部サービスには接続せず、プラグインを 1 つずつ読み込んで実行しました。
:::

## 🌱 data: データから課題を見つける

| スキル | できること |
|---|---|
| `analyze` | 質問に答える形でデータを分析する |
| `explore-data` | 初めて見るデータの件数、欠損、分布を調べる |
| `write-query` | やりたいことを伝えて SQL を書いてもらう |
| `create-viz` | Python でグラフを作る |
| `build-dashboard` | ブラウザで開ける HTML のダッシュボードを作る |
| `validate-data` | 共有する前に、分析の計算や結論を点検する |
| `data-context-extractor` | 社内の用語や指標の定義をまとめたスキルを作る |

ほかに `sql-queries`、`data-visualization`、`statistical-analysis` があります。この 3 つは Claude が必要に応じて使う知識集で、自分では呼び出せません。

### 使ってみる

カートの記録 2,025 行を CSV で用意しました。4,000 円台の購入率をわざと下げ、重複した行も 25 行混ぜています。

```text
/data:analyze data/carts.csv は、カートに商品を入れた人の記録です
（total は合計金額、purchased は購入したか）。
送料は 5,000 円以上で無料、未満は 500 円です。
送料無料の基準額の手前で、購入をやめている人が多いかを調べてください。
```

結果の抜粋です。

| 合計金額 | 人数 | 購入をやめた人 | やめた割合 |
|---|---:|---:|---:|
| 3,000 円台 | 390 | 165 | 42.3% |
| **4,000 円台（基準額の手前）** | **310** | **182** | **58.7%** |
| 5,000 円台 | 255 | 58 | 22.7% |

4,000 円台の落ち込みを見つけ、重複した 25 行も自分で気づいて除いていました。別のスクリプトで集計し直したところ、数字は一致しました。

さらに、頼んでいない注意点も書かれていました。

> このデータにはやめた理由がないため、送料が原因とは断定できません。

`analyze` の手順には、結果を見せる前に件数や欠損を確認する工程が入っています。数字だけを受け取って早合点するのを防ぎやすくなります。

## 🌱 product-management: 仕様書にまとめる

| スキル | できること |
|---|---|
| `write-spec` | 課題やアイデアから仕様書（PRD）を書く |
| `sprint-planning` | メンバーの稼働をもとにスプリントの計画を立てる |
| `roadmap-update` | ロードマップを作る、優先順位を見直す |
| `stakeholder-update` | 経営層や開発者など、相手に合わせた進捗報告を書く |
| `synthesize-research` | インタビューやアンケートの結果を整理する |
| `competitive-brief` | 競合の製品を比較する |
| `metrics-review` | 指標の変化を確認し、次の行動を提案する |
| `brainstorm` / `product-brainstorming` | アイデア出しや、前提を疑う壁打ちをする |

### 使ってみる

`write-spec` は、足りない情報を質問しながら進めるスキルです。今回は分かっていることを先に渡し、決まっていない点は質問として残してもらいました。

```text
/product-management:write-spec カートに「あと○円で送料無料」と表示する機能の仕様書を書いてください。
課題: 合計が 4,000 円台の人の 58.7% が購入をやめている（5,000 円台は 22.7%）
対象: スマホと PC の購入者
制約: 2 週間でリリース。送料の計算ルール（src/shipping.js）は変えない
成功の目安: 4,000 円台の離脱率を下げる
追加の質問はせず、決まっていない点は Open Questions に書いてください。
```

仕様書は、課題、目標、**やらないこと**、ユーザーストーリー、優先度付きの要件、成功指標、未決事項の順にまとまりました。
必須の要件には、確認できる条件が付いています。

> - 4,999 円で「あと 1 円」、5,000 円で「送料無料です」と出る
> - 数量変更や削除で合計が変わると、表示も更新される

役に立ったのは、私が考えていなかった次の 2 点です。

- **離島の扱い**: 離島は 5,000 円以上でも 800 円かかるので、「送料無料」と言い切らない。`src/shipping.js` を読んで見つけていました。
- **成功指標の落とし穴**: 買い足した人は 5,000 円台に移るため、機能が効いても 4,000 円台の離脱率は下がらないことがある。

一方で、「離脱率を 50% 以下にする」という目標値は、Claude が仮に置いたものです。出力にも「仮置き」と書かれていました。こうした数字は、自分たちで決め直します。

## 🌱 design: 画面の問題を見つける

| スキル | できること |
|---|---|
| `accessibility-review` | WCAG 2.1 AA をもとにアクセシビリティを確認する |
| `design-critique` | 使いやすさ、情報の優先順位、一貫性を批評する |
| `ux-copy` | ボタンやエラーメッセージの文言を考える、見直す |
| `design-handoff` | デザインから、開発者に渡す仕様をまとめる |
| `design-system` | デザインシステムの点検、文書化、拡張をする |
| `user-research` | インタビューやテストの計画を立てる |
| `research-synthesis` | 調査の結果を、気づきと提案に整理する |

WCAG は、Web の使いやすさに関する国際的なガイドラインです。AA は 3 段階の真ん中で、多くのサイトが目標にしています。

### 使ってみる

Figma がなくても、HTML やスクリーンショットを渡せば使えます。表示を追加する前のカート画面を確認してもらいました。

```html:src/cart.html（抜粋）
<style>
  .note { color: #aaa; font-size: 12px; }
  .btn { display: inline-block; background: #ff9f43; color: #fff; padding: 4px 10px; font-size: 14px; }
  input { outline: none; border: 1px solid #ccc; }
</style>

<img src="/img/item-001.jpg">
<input id="coupon" type="text" placeholder="クーポンコード">
<p class="note">5,000 円以上のお買い上げで送料無料</p>
<div class="btn" onclick="checkout()">購入手続きへ</div>
```

```text
/design:accessibility-review src/cart.html を確認してください。
重要度の高い順に表にまとめ、コントラスト比も示してください。ファイルは変更しないでください。
```

12 件の指摘がありました。一部を抜粋します。

| 重要度 | 問題 | 修正案 |
|---|---|---|
| 重大 | 購入ボタンが `div` で、キーボードでは操作できない | `<button type="button">` に変える |
| 重大 | 購入ボタンの文字と背景のコントラスト比が 2.04:1（必要なのは 4.5:1） | 文字色を `#333` にする（6.19:1） |
| 主要 | 送料の注記のコントラスト比が 2.32:1 | 文字色を `#595959` にする |
| 主要 | クーポン欄にラベルがない | `<label for="coupon">` を追加する |

最も重い指摘は、**マウスを使わない人が購入に進めない**というものでした。見た目には問題がないので、画面を眺めるだけでは気づきにくい点です。
修正案に具体的な色が書かれているので、そのまま直せます。コントラスト比は別に計算して、正しいことを確認しました。

ただし、これはコードを読んだだけの確認です。キーボードやスクリーンリーダーでの操作は、実際に試す必要があります。

### frontend-design との違い

名前の似たプラグインに、`claude-plugins-official` の `frontend-design` があります。
`frontend-design` は画面を**作る**ためのもの、`design` は画面を**確認・改善する**ためのものです。

| 項目 | `frontend-design` | `design` |
|---|---|---|
| 目的 | ありきたりでない見た目の画面を作る | デザインの業務全般を支援する |
| 主な成果物 | HTML や CSS などのコード | 監査の結果、批評、仕様、文言などの文書 |
| スキル | 1 個 | 7 個 |
| MCP サーバーの設定 | なし | 9 個 |
| 常に使うトークン | 約 80 | 約 620 |

役割が違うので、両方入れても困りません。
`frontend-design` で画面を作り、`/design:accessibility-review` や `/design:design-critique` で確認して、指摘を直してもらう、という順番で使えます。

## 🌱 engineering: コードをレビューする

| スキル | できること |
|---|---|
| `architecture` | 技術選定の理由を ADR（設計判断の記録）として残す |
| `system-design` | システムや API、データの構造を設計する |
| `code-review` | セキュリティ、性能、正しさ、保守性を確認する |
| `testing-strategy` | テストの計画を立てる |
| `debug` | 再現、切り分け、原因の特定、修正の順に進める |
| `deploy-checklist` | リリース前の確認項目を作る |
| `incident-response` | 障害の重大度の判断、状況の連絡、振り返りをする |
| `tech-debt` | 技術的負債を洗い出し、優先順位を付ける |
| `documentation` | README や手順書を書く |
| `standup` | コミットなどから朝会の報告を作る |

### 使ってみる

「あと○円で送料無料」を表示するコードに、わざと 2 つの不具合を入れました。

```js:src/shipping.js（追加した部分）
export function remainingForFree(total) {
  return total > 5000 ? 0 : 5000 - total + 1;
}

export function renderNotice(el, total, couponName) {
  const rest = remainingForFree(total);
  el.innerHTML = rest === 0
    ? `送料無料です（クーポン: ${couponName}）`
    : `あと ${rest} 円で送料無料（クーポン: ${couponName}）`;
}
```

```text
/engineering:code-review src/shipping.js の、まだコミットしていない変更をレビューしてください。
カートに「あと○円で送料無料」と表示する機能です。
couponName は URL のクエリから受け取ります。ファイルは変更しないでください。
```

入れた不具合は、2 つとも見つかりました。

| 重大度 | 問題 |
|---|---|
| Critical | URL から来る `couponName` をそのまま `innerHTML` に入れていて、XSS になる |
| High | 残額が常に 1 円多い。5,000 円ちょうどでも「あと 1 円」と表示される |

ほかに、クーポンがないと「クーポン: null」と出ること、離島でも「送料無料です」と出ること、テストがないことなど、5 件の改善提案がありました。
最後に「Request Changes（要修正）」と判定が付くので、次に何をすればよいかも分かります。

`couponName` がどこから来るかは、この差分だけでは分かりません。**値の出どころや使われ方を依頼に書く**と、指摘が具体的になります。

### 標準の /code-review との違い

Claude Code には、`/code-review` という同じ名前の標準コマンドもあります。
バグを探して直すなら標準の `/code-review`、性能やテスト不足まで広く確認し、判定を文書で残すなら `/engineering:code-review` が向いています。

2 つに同じ変更をレビューさせた結果は、次の記事で比べています。最初に試すスキルとしておすすめの `deploy-checklist` や、`architecture` の実際の出力も載せています。

https://zenn.dev/aew2sbee/articles/claude-code-engineering-plugin

`testing-strategy` の実際の出力は、テストの記事に載せています。

https://zenn.dev/aew2sbee/articles/claude-code-testing

## 🌱 どれを入れるか

| 立場 | おすすめ |
|---|---|
| 個人開発をしている | `design` と `product-management`。1 人では抜けやすい視点を補える |
| チームで開発しているエンジニア | `engineering`。設計の記録や障害対応の形をそろえられる |
| 企画を担当している | `product-management` と `data`。数字の確認から仕様書まで進められる |
| まず試したい | `design`。手元の HTML を渡すだけで結果が出る |

使わない期間は、アンインストールせずに無効化できます。

```bash
claude plugin disable data@knowledge-work-plugins
```

## 🌱 注意点

- **MCP サーバーの設定も一緒に入る**: Slack や Notion、Figma などの設定が含まれています。接続しなくてもスキルは使えます。使わないサーバーは、`/mcp` の画面で無効にできます。
- **設定が空のサーバーもある**: `data` の Snowflake、Databricks、Definite は、接続先の URL が空です。使うには、自分の環境の URL を設定する必要があります。
- **似たスキルがある**: 調査結果の整理は、`design` の `research-synthesis` と `product-management` の `synthesize-research` の両方でできます。両方入れたときは、スラッシュコマンドで指定すると確実です。
- **英語で返ることがある**: 手順書は英語で書かれています。日本語で受け取りたいときは、依頼に「日本語で」と書いておくと安心です。
- **渡すデータに気をつける**: 顧客の情報や社内の数字を渡す前に、会社のルールを確認してください。
- **最後は人が判断する**: 仕様書の目標値のように、Claude が仮に置いた内容が混ざります。根拠のない数字がないかを確かめてから使います。

## 🌱 まとめ

- 4 つのプラグインは、職種ごとの作業手順をまとめたもの。確認の観点と出力の形がそろう
- `data` で課題を見つけ、`product-management` で仕様にし、`design` で画面を、`engineering` でコードを確認する、という流れで使える
- 外部サービスにつながなくても、CSV や HTML、コードを渡せば十分に役立つ
- README のコマンド名は、実際のスキル名と違うことがある
- すべて入れる必要はない。自分に足りない視点のものを 1 つ選んで試す

`frontend-design` など、Anthropic 製のほかのプラグインは、次の記事で紹介しています。

https://zenn.dev/aew2sbee/articles/claude-code-official-plugins

## 🌱 参考

https://github.com/anthropics/knowledge-work-plugins/tree/main/engineering

https://github.com/anthropics/knowledge-work-plugins/tree/main/design

https://github.com/anthropics/knowledge-work-plugins/tree/main/product-management

https://github.com/anthropics/knowledge-work-plugins/tree/main/data

https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design

https://code.claude.com/docs/ja/plugins

https://www.w3.org/TR/WCAG21/
