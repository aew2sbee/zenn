---
title: "[Claude Code] 公式engineeringプラグインの使い方とメリット、標準の/code-reviewとの違い" # 記事のタイトル
emoji: "🧠" # アイキャッチとして使われる絵文字（1文字だけ）
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["claudecode", "claude", "ai", "コードレビュー", "初心者向け"] # タグ。["markdown", "rust", "aws"]のように指定する
published: false # 公開:true / 非公開:false
---

## 🌱 はじめに

`engineering` は、設計の記録、デバッグ、コードレビュー、障害対応など、開発でよくある作業の進め方をまとめた Anthropic 製のプラグインです。

入れてみると、2 つの疑問が出てきました。

- 普通に「デバッグして」と頼むのと、何が違うのか
- 標準の `/code-review` があるのに、`/engineering:code-review` はいつ使うのか

この記事では、同じ依頼を「スキルあり」と「スキルなし」、「標準」と「プラグイン」で実行し、結果を比べながら使い方とメリットを解説します。

:::message
この記事の内容は、2026 年 12 月 29 日時点の `engineering` v1.2.1 と、Claude Code v2.1.358（モデルは Opus 5.6）をもとにしています。
同じ依頼でも、出力は実行のたびに変わります。
:::

## 🌱 結論

- `engineering` のメリットは、**報告や記録の形が決まること**。今回の比較では、スキルがなくても、原因や結論はほぼ同じだった
- 向いているのは、設計の記録やデプロイの確認項目など、チームで残す文書を作るとき
- コードレビューは、バグを深く探すなら標準の `/code-review`、性能・命名・テスト不足まで広く見るなら `/engineering:code-review`
- 最初に試すなら `/engineering:deploy-checklist` がおすすめ。外部サービスにつながなくても使え、確認漏れに気づきやすい

## 🌱 engineering とは

中身は、10 個のスキル（Claude への指示を書いた Markdown）と、外部サービスへの接続設定です。独自のプログラムは入っていません。

| スキル | 作ってくれるもの |
|---|---|
| `architecture` | 設計の選択肢を比べ、決めた理由を残す記録（ADR） |
| `system-design` | 要件の整理から始める、システムの設計書 |
| `code-review` | 問題点と提案の表、マージしてよいかの判定 |
| `debug` | 再現、原因、修正案、再発防止をまとめた報告 |
| `testing-strategy` | テストの計画とケースの例 |
| `tech-debt` | 後回しにした問題（技術的負債）に優先順位を付けた一覧 |
| `documentation` | README、API の説明、運用手順書など |
| `deploy-checklist` | デプロイ前後の確認項目と、元に戻す条件 |
| `incident-response` | 障害の重大度の判定、状況報告、振り返りの文書 |
| `standup` | 朝会で使う「昨日・今日・困りごと」の報告文 |

もともとは、Anthropic のデスクトップアプリ Cowork 向けに作られたプラグインですが、README には Claude Code でも動くと書かれています。

## 🌱 インストール方法

ターミナルで次のコマンドを実行します。

```bash
claude plugin marketplace add anthropics/knowledge-work-plugins
claude plugin install engineering@knowledge-work-plugins
```

新しいセッションを始めて `/engineering:` と入力し、スキルが候補に出れば準備は完了です。

## 🌱 使い方

`/engineering:スキル名` の後ろに、状況を書きます。

```text
/engineering:architecture イベントの受け渡しに Kafka と SQS のどちらを使うか。2 週間でリリース、運用は 2 名
/engineering:incident-response 決済 API が 503 を返している
/engineering:standup 昨日は集計の不具合を修正。今日はレビュー。DB の権限待ちで止まっている
```

期限や人数などの制約、エラーの全文、直前に変えたことを書いておくと、結果が具体的になります。

スキル名を書かずに「README を書いて」のように頼んだときも、内容が合うと Claude が判断すれば、自動で使われます。

:::message
`/standup` のように、`engineering:` を省いても動くことがあります。
ただし、`/debug` と `/code-review` は Claude Code に標準で入っている別のコマンドです。間違えないように、`/engineering:` から書くのがおすすめです。
:::

### 出力の保存先

結果は、基本的にチャットに表示されます。10 個のスキルのどれにも、保存先やファイル名の指定はありません。
ファイルの作成を許可して、1 回ずつ試した結果です。

| 依頼 | 作られたファイル |
|---|---|
| `architecture`（保存先を書かない） | なし |
| `deploy-checklist`（保存先を書かない） | なし |
| `documentation` で「README を書いて」 | `README.md` |
| `architecture` で「`docs/adr/0001-daily-sales.md` に保存して」 | 指定したファイル |

ファイルに残したいときは、依頼に保存先を書きます。

```text
/engineering:architecture 〜を決めたいです。docs/adr/0001-daily-sales.md に保存してください
```

保存先の決まりはないので、たとえば次のように分けると探しやすくなります。

```text
docs/
├── adr/              # architecture
│   └── 0001-daily-sales.md
├── design/           # system-design
├── test-plans/       # testing-strategy
├── deploy/           # deploy-checklist
│   └── v1.1.0.md
├── postmortems/      # incident-response（障害の振り返り）
│   └── 2026-12-29-payment-503.md
├── runbooks/         # documentation（運用手順書）
└── tech-debt.md      # tech-debt
```

最初からすべてを用意する必要はありません。後から読み返すことが多い `docs/adr/` だけで始めれば十分です。
`code-review`、`debug`、`standup` の結果はその場で使うものなので、PR やチャットに貼るほうが向いています。

毎回書くのが手間なら、`CLAUDE.md` に保存先を書いておく方法もあります。

```md:CLAUDE.md
## ドキュメントの保存先
- ADR: `docs/adr/<4桁の連番>-<内容>.md`
- デプロイのチェックリスト: `docs/deploy/<バージョン>.md`
- 障害の振り返り: `docs/postmortems/<日付>-<内容>.md`
```

この設定で 1 回ずつ試すと、ADR とデプロイのチェックリストは、依頼に保存先を書かなくても保存されました。
一方、障害の振り返りはチャットに表示されただけでした。確実に残したいときは、依頼にも「保存してください」と書きます。

## 🌱 実際に使ってみる

題材は、注文を日付ごとに合計する小さな関数です。

```js:src/sales.js
/** 注文を日付ごとに集計する */
export function sumByDate(orders) {
  const totals = {};
  for (const { orderedAt, amount } of orders) {
    const d = new Date(orderedAt);
    const month = String(d.getMonth() + 1).padStart(2, "0");
    const day = String(d.getDate()).padStart(2, "0");
    const key = `${d.getFullYear()}-${month}-${day}`;
    totals[key] = (totals[key] ?? 0) + amount;
  }
  return totals;
}
```

この関数には、わざと不具合を残しています。日付が**実行環境のタイムゾーン**で決まるため、日本時間の PC ではテストが成功し、UTC（協定世界時）で動く CI では失敗します。

### debug: 手元では成功するのに、CI で失敗する

```text
/engineering:debug npm test が手元（日本時間のPC）では成功するのに、CI（UTC）では失敗します。
CIでは 2026-12-01 の合計が 3000 にならず、2026-11-30 に 1000、2026-12-01 に 2000 と分かれます。
日本語で報告してください。ファイルは変更しないでください。
```

報告は、再現 → 根本原因 → 修正案 → 注意点 → 再発防止の順にまとまっていました。一部を抜粋します。

> **再現**: 手元のPCでタイムゾーンだけを変えて `npm test` を実行し、CIと同じ失敗を再現しました
>
> **根本原因**: `src/sales.js:6-8` の `getMonth()`、`getDate()`、`getFullYear()` は、実行環境のタイムゾーンでの値を返します
>
> **注意点**: CIに `TZ=Asia/Tokyo` を設定するだけでは不十分です。テストは通りますが、不具合は残ります

再発防止には、`2026-12-01T00:00:00+09:00` のような日付の境目を確認するテストが 3 件挙がりました。

### architecture: 設計の判断を記録に残す

ADR（Architecture Decision Record）は、「何を、なぜ選んだか」を残す短い文書です。

```text
/engineering:architecture 売上の日別集計を、リクエストのたびに計算するか、夜間バッチで集計テーブルに保存するか決めたいです。
注文は1日1,000件、運用は2名、2週間後にリリースします。日本語で書いてください。ファイルは変更しないでください。
```

結論は「リクエストのたびに計算する」でした。比較表の一部です。

| 観点 | A: リクエスト時に計算 | B: 夜間バッチで保存 |
|---|---|---|
| 運用負荷 | 低い（新しく監視するものがない） | 中程度（失敗の検知と復旧が必要） |
| データの鮮度 | 当日分も即時に反映 | 前日分まで |
| 長期間の表示 | 件数に比例して遅くなる | 速いまま |

Claude は、判断の前に計算時間を実際に測っていました（31 日分で約 13 ミリ秒）。
「集計 API の 95 パーセンタイル（100 回中 95 回が収まる応答時間）が 500 ミリ秒を超えたら見直す」という目安と、作業項目のチェックリストも付いています。

### deploy-checklist: デプロイの前に確認する

```text
/engineering:deploy-checklist sales-api v1.1.0。注文テーブルに列を追加するマイグレーションがあります。
機能フラグは使いません。デプロイは手動、運用は2名です。日本語で書いてください。ファイルは変更しないでください。
```

一般的な確認項目が並ぶだけかと思っていましたが、最初に「**現状はデプロイ不可です**」と書かれていました。理由は次の 3 つです。

- 日付の集計が、サーバーのタイムゾーンに依存している
- マイグレーション（データベースの構造を変える処理）のファイルが見つからない
- `package.json` のバージョンが `1.0.0` のまま

どれも、実際のファイルを調べないと分からない内容です。
「アプリだけを v1.0.0 に戻し、追加した列は残す」のように、元に戻す手順も状況に合わせて書かれていました。

## 🌱 スキルなしで頼んだ場合との違い

`debug` と `architecture` は、スキル名だけを外した同じ文章でも実行しました。

| | スキルあり | スキルなし |
|---|---|---|
| `debug` の原因の特定 | タイムゾーンと特定 | 同じ |
| `debug` の再発防止 | 独立した項目で、テストを 3 件提示 | 注意点の中に 1 行 |
| `architecture` の結論 | リクエスト時に計算 | 同じ |
| `architecture` の記録としての項目 | ステータス、決定者、作業項目のチェックリストがある | ない |

原因の特定と結論は、どちらも同じでした。スキルなしでも計算時間を測り、日付の不具合にも気づいています。

**スキルを使うと賢くなるのではなく、報告の形が決まる**、というのが試した感想です。
その場で直して終わりなら、普通に頼めば十分です。後から読み返す記録や、チームに渡す文書なら、スキルを使う意味があります。

## 🌱 メリット

- **書式を考えなくてよい**: ADR や障害の振り返りなど、書き慣れない文書でも必要な項目がそろいます。
- **忘れやすい項目が最初から入っている**: 元に戻す条件、再発防止のテスト、見直しの目安などです。
- **外部サービスにつながなくても使える**: この記事の例は、すべて連携なしで実行しました。
- **連携すると、情報を集める手間が減る**: GitHub、Slack、Linear、Asana、Atlassian、Notion、Datadog、PagerDuty の接続設定が入っています。`/mcp` の画面でサインインすると使えます（今回は試していません）。

## 🌱 標準の /code-review との違い

名前は同じですが、中身は別のものです。

| | `/code-review`（標準） | `/engineering:code-review` |
|---|---|---|
| 目的 | 変更に含まれるバグを探す | セキュリティ、性能、正しさ、保守性を確認する |
| 対象の指定 | 省略すると、ブランチの変更を調べる | PR の URL やファイルを書く（省略したら質問するよう指示されている） |
| 結果の形 | 指摘の一覧 | 問題点と提案の表、良い点、マージの判定 |
| コードの修正 | `--fix` でできる | 専用のオプションはない |
| PR へのコメント | `--comment` でできる | 専用のオプションはない |
| レビューの強さ | `low`〜`max` から選べる | 選べない |
| 動く場所 | 会話とは別の場所（バックグラウンド） | 今の会話の中 |

### 同じ変更をレビューさせてみる

顧客ごとの平均売上を求める関数を、新しいブランチに追加しました。問題をいくつか仕込んでいます。

```js:src/report.js
import { sumByDate } from "./sales.js";

/** 名前で検索した顧客ごとに、1 日あたりの平均売上を求める */
export async function buildReport(db, keyword) {
  const customers = await db.query(
    `SELECT id, name FROM customers WHERE name LIKE '%${keyword}%'`
  );

  const report = [];
  for (const c of customers) {
    const orders = await db.query(
      "SELECT ordered_at AS orderedAt, amount FROM orders WHERE customer_id = ?",
      [c.id]
    );
    const x = Object.values(sumByDate(orders));
    const total = x.reduce((sum, amount) => sum + amount, 0);
    report.push({ name: c.name, average: Math.round(total / x.length) });
  }
  return report;
}
```

`claude -p`（対話なしで 1 回だけ実行する方法）で、それぞれ 2 回ずつ実行しました。

```text
/code-review
```

```text
/engineering:code-review src/report.js
```

主な指摘を表にまとめました。2 回とも指摘されたものを ○、2 回とも指摘されなかったものを − としています。

| 指摘の内容 | 標準 | プラグイン |
|---|---|---|
| 検索語で SQL を書き換えられる（SQL インジェクション） | ○ | ○ |
| 注文が 0 件の顧客で、平均が `NaN` になる | ○ | ○ |
| サーバーのタイムゾーンで平均が変わる | ○ | ○ |
| 金額が文字列で返ると、足し算にならない | ○ | ○ |
| 注文日時が空のとき、平均が狂う | ○ | − |
| 注文日時にタイムゾーンの情報がないとき、日付がずれる | ○ | − |
| 顧客の数だけ SQL を実行している（N+1 問題） | − | ○ |
| 変数名 `x` では中身が分からない | − | ○ |
| `buildReport` のテストがない | − | ○ |
| かかった時間 | 107 秒、101 秒 | 32 秒、52 秒 |

重大なバグは、どちらも見つけました。違いが出たのは、その先です。

- **標準は、間違った結果になる条件を細かく調べる**: 「`ordered_at` が空の 500 円の注文と、12/1 の 1500 円の注文がある顧客は、平均が 1000 円になる」のように、入力と結果の例が全部の指摘に付いていました。
- **プラグインは、動くけれど直したほうがよい点も見る**: 性能、命名、テスト不足のほか、「注文の取得クエリはプレースホルダーを正しく使っている」のような良い点も書かれていました。最後の判定は、2 回とも Request Changes（要修正）でした。

標準で命名などの軽微な指摘も見たいときは、`--include-nits` を付けます。標準のオプションは、次の記事で詳しく解説しています。

https://zenn.dev/aew2sbee/articles/claude-code-code-review-options

### 使い分け

| 場面 | 使うもの |
|---|---|
| 実装中や、PR を出す前にバグを探す | `/code-review` |
| 見つかったバグをそのまま直す、PR にコメントする | `/code-review --fix`、`/code-review --comment` |
| 性能やテスト不足も含めて、広く意見がほしい | `/engineering:code-review` |
| マージしてよいかの判定と理由を、文書で残したい | `/engineering:code-review` |

1 つだけ選ぶなら、標準の `/code-review` をおすすめします。今回の比較では間違った結果になる条件をより多く見つけ、修正や PR へのコメントまで続けて行えるためです。

#### 不安なときは、両方使ってもよい

片方だけが見つけた問題もあったので、両方使うと互いの抜けを補えます。その場合は、次の順番がおすすめです。

1. `/code-review` でバグを探し、直す
2. 直した後のコードに `/engineering:code-review` を実行し、性能、命名、テスト不足を確認する

先にバグを直しておくと、同じ指摘が 2 回出にくくなります。
プラグインは今の会話の中で動くため、1 回目の結果に影響されない意見がほしいときは、新しいセッションで実行します。

時間とトークンの消費は増えるので、毎回両方を使う必要はありません。変更の内容で決めます。

| 変更の内容 | 使うもの |
|---|---|
| 文言の修正など、小さな変更 | 標準だけ |
| 普段の機能追加 | 標準だけ（データベースの処理が多いなら両方） |
| 認証、決済、個人情報に関わる変更や、大きな変更 | 両方 |

:::message
両方で問題が見つからなくても、バグがないとは言い切れません。同じモデルで動かすと、同じ見落としをする可能性があります。
重要な変更では、テストの実行と人のレビューも行ってください。
:::

## 🌱 注意点

- **README のコマンド名が一部古い**: README には `/review` と `/incident` がありますが、実際のスキル名は `code-review` と `incident-response` です。`/review` と入力すると、標準の `/code-review` が動きます。
- **README の個人設定は、効かない可能性がある**: チーム名や技術スタックを設定ファイルに書く方法が載っていますが、10 個のスキルのどれにも、それを読む指示はありませんでした。毎回伝えたい情報は、`CLAUDE.md` に書くほうが確実です。
- **見出しの言語は安定しない**: スキルが英語で書かれているため、日本語で頼んでも、見出しが「Critical Issues」のように英語になることがありました。気になる場合は「見出しも日本語で」と伝えます。
- **使わない接続設定も入る**: 不要なサーバーは、`/mcp` の画面で無効にできます。
- **使わなくても、少しトークンを使う**: `claude plugin details engineering@knowledge-work-plugins` で確認すると、スキルの説明文などで、毎回のセッションに約 870 トークンが加わる見積もりでした。

## 🌱 まとめ

- `engineering` は、開発の文書や報告の「型」を Claude に渡すプラグイン
- 答えの中身は普通に頼んだときと大きく変わらないので、記録として残したい作業に使う
- `/code-review` と `/engineering:code-review` は別物。バグ探しは標準、広い観点での確認はプラグイン
- 名前が重なるコマンドがあるので、`/engineering:` から書く

私は、普段のレビューは標準の `/code-review` のまま、`deploy-checklist` と `architecture` をプラグインから使うのがよいと感じました。

テストの計画を作る `testing-strategy` は、次の記事で実際の出力を紹介しています。

https://zenn.dev/aew2sbee/articles/claude-code-testing

## 🌱 参考

https://github.com/anthropics/knowledge-work-plugins/tree/main/engineering

https://code.claude.com/docs/ja/code-review-local

https://code.claude.com/docs/ja/skills

https://code.claude.com/docs/ja/mcp
