# Apitory Agent Skills（日本語版）

AIコーディングエージェント向けの、小さいスキル集です。公開前に下の約束と照らして点検しています。
1スキル1つの痛み、Markdownのみ、スクリプトなし。

あなたのAIを、1つの仕事で少し賢くする小さな部品です。危険なプログラムは一切含まれていません。全部、ただの文章です。外部に情報を送る指示もありません。不安でしたら、導入前にあなたのAIに読ませて、安全か確かめることをお勧めします。快適なAIライフを！

[English README](README.md)

## クリーン設計

全スキル共通の約束です。各スキルは全文を読める長さなので、インストール前に文面と照らして確認できます。

- **Markdownのみ。** スクリプトも実行コードもありません。スキルが提案する
  コマンドは読み取り専用の一覧取得だけです（例: `gh pr list`）。
- **テレメトリなし、データ送信なし。** どこにも勝手に連絡せず、あなたの
  データをApitoryや他所へ送る指示もありません（あなたが明示的に確認した
  外部アクションを除く）。検索・ページ表示・`gh`一覧で情報源を読む時は、
  その問い合わせ自体が相手サービスに届きます。
- **認証情報に触れません。** 読む・求める・保存する・入力する指示は
  ありません。認証の壁に当たりうるスキルでは、止まって報告するよう
  明記しています。
- **読み取りが既定。** 削除・マージ・送信・提出・支払いは、必ず人間の
  明示的な確認が先です。
- **ライセンスと出典を明記。** 全てMIT。着想元があるスキルは、出典と
  そのライセンスを1行で表示します。
- **小さいことが仕様。** 1スキル1つの痛み、上限80行（現在最長52行）。
  信じる前に全文を読める長さです。

どれか1つでも破るスキルがあれば、それはバグです。報告してください。

## スキル一覧

| Skill | Use when | Input | Output | Cannot |
|---|---|---|---|---|
| [no-failure-loop](skills/no-failure-loop/SKILL.md) | 作業・コマンド・ビルド・ログイン・提出が失敗した時、委任時、完了報告の前 | エラー出力、試した方法 | 止める/切り替える判断、記録、証拠確認 | 根本原因の修正、権限の付与 |
| [flaky-test-ledger](skills/flaky-test-ledger/SKILL.md) | CIが時々落ちる時、再実行で通った時、隔離の優先順位を決める時 | テストごとのCI履歴 | 失敗回数と無駄時間で順位付けしたflaky候補 | 1回の失敗でflakyと断定、根本原因の修正 |
| [dependabot-triage](skills/dependabot-triage/SKILL.md) | 依存関係PRが溜まった時、マージ順を決める時、リリース前 | 未マージのDependabot/Renovate PR一覧 | リスクと手間で分けたマージ順 | マージ実行、破壊的変更なしの保証 |
| [stale-pr-ledger](skills/stale-pr-ledger/SKILL.md) | PRが止まって見える時、朝会・リリース前、催促先を決める時 | レビュアーと日付付きの未マージPR一覧 | 待ち時間順のPR一覧と待ち先 | コードレビュー、承認、マージ可否の判断 |
| [find-agent-skills](skills/find-agent-skills/SKILL.md) | 「X用のskillある？」と聞かれた時、新規作成の前、大きなskill集を疑う時 | やりたいこと、候補skillの一覧 | ライセンス・行数・安全性付きの候補表と推薦1つ | 第三者コードのインストール・実行・保証 |
| [duty-roster-ledger](skills/duty-roster-ledger/SKILL.md) | 当番表に空席がある時、同じ人に偏る時、新しい期間を埋める時 | メンバー一覧、期間、制約 | 負担回数・空席・偏り付きの当番表案 | 本人への通知、カレンダー書き込み、公平さの裁定 |
| [issue-triage-ledger](skills/issue-triage-ledger/SKILL.md) | issueが止まって見える時、リリース・仕分け会議の前、ブロック状況が不明な時 | 日付と担当付きの未解決issue一覧 | 待ち先・待ち日数・次の一手の台帳 | issueの修正、クローズ、ラベル付け、コメント |
| [safe-browser-check](skills/safe-browser-check/SKILL.md) | 「生きてる？」「ページ変わった？」と確認する時、行動前の現状確認 | URLと事前に述べた期待 | 期待と実測の対比メモ、スクリーンショット等の証拠 | ログイン、フォーム送信、購入、サイトの変更 |
| [airtable-base-health](skills/airtable-base-health/SKILL.md) | Airtableが散らかって見える時、掃除の前、被害規模を知りたい時 | テーブルごとのCSVエクスポート、または貼り付けたレコード | 重複・空欄・古い行の数と、優先順位付きの直し方 | Airtableへの接続、レコード編集、業務上の正しさの判断 |
| [hubspot-portal-cleanup](skills/hubspot-portal-cleanup/SKILL.md) | HubSpotが膨らんで見える時、移行の前、消せるものを知りたい時 | コンタクト・会社・取引・プロパティ一覧のエクスポート | 重複・滞留・未使用プロパティの候補台帳（件数付き） | HubSpot内の削除、マージ、編集 |
| [grill-the-plan](skills/grill-the-plan/SKILL.md) | 計画がうまくいきすぎて見える時、金や時間をかける前、見落としが気になる時 | 計画、目標、期限 | 質問台帳（答え、根拠または未確認、未決事項の順位） | 代わりに決めること、計画の成功保証 |
| [reliability-audit-ledger](skills/reliability-audit-ledger/SKILL.md) | 公開の前、障害の後、これが死んだら何が止まるか知りたい時 | 構成メモ、サービス一覧、バックアップ設定、手順書 | 単一障害点・未検証の復旧・欠けた手順書の台帳 | 切り替え試験、システムの修正、信頼性の保証 |
| [mobile-app-design-check](skills/mobile-app-design-check/SKILL.md) | モバイル画面の確認、出す前、使いやすいか知りたい時 | スクリーンショット、モック、状態付きの画面説明 | 深刻度別の指摘、欠けた状態、主作業までのタップ数 | 実機試験、ブランドの好みの判定、作り直し |
| [research-brief-ledger](skills/research-brief-ledger/SKILL.md) | 調べものをする時、選択肢を比べる時、外の事実で決める前 | 質問、候補の出典 | 主張台帳（出典・日付・確認済み/未確認、未決事項の順位） | 出典の正しさの保証、読むことの代わり |
| [postgres-query-check](skills/postgres-query-check/SKILL.md) | クエリが遅い時、移行の前、スキーマ変更の確認 | クエリ/スキーマの文面、分かれば行数 | 影響範囲順の指摘台帳、戻し方付きの直す順番 | クエリ実行、DB接続、性能の保証 |
| [expo-app-check](skills/expo-app-check/SKILL.md) | ストア提出の前、最初の本番ビルド、審査で落ちた時 | アプリ設定、eas.json、権限一覧、出すストア | 公開前台帳（欠け、却下リスク、直し方、担当。止まるものが先） | ビルド、提出、審査通過の保証 |
| [ticket-triage-ledger](skills/ticket-triage-ledger/SKILL.md) | 問い合わせが溜まった時、どれから答えるか決める時 | 件名と日付の一覧（個人情報なし） | 緊急度・待ち時間・次の一手の台帳、下書きは別枠 | 返信送信、チケットを閉じる、返金の約束 |
| [task-ledger](skills/task-ledger/SKILL.md) | タスクが散らかった時、何が止まってるか分からない時 | 日付付きタスク一覧やエクスポート | 期限・待ち先・滞留日数の台帳と件数 | 移動・割り当て・完了、リマインド送信 |
| [shopify-store-check](skills/shopify-store-check/SKILL.md) | 開店前、定期チェック、注文の様子がおかしい時 | 商品一覧、在庫、配送ゾーン、ポリシー | 顧客影響順の指摘台帳、止まるものが先 | 価格・在庫・設定の変更、テスト注文 |
| [meeting-action-ledger](skills/meeting-action-ledger/SKILL.md) | 会議が終わったが、何が決まったか曖昧な時 | 会議メモ | 決定・担当と期限付きの宿題・未決を分けた台帳 | グループの代わりに決める、リマインド送信 |
| [invoice-ledger](skills/invoice-ledger/SKILL.md) | 請求書が溜まって、どれが遅れてるか分からない時 | 金額と期限のある請求書一覧 | 期限順の台帳と、遅れ・直近期限の合計 | 支払い・支払い承認、催促の送信 |
| [spreadsheet-cleanup-ledger](skills/spreadsheet-cleanup-ledger/SKILL.md) | 表が散らかって、どこから直すか分からない時 | 表のコピーやエクスポート | 重複・空欄・表記ゆれの件数と直し候補の順位 | 元の表の編集・統合・行削除 |

## インストール

skills CLI で（第三者のCLIを実行します。フォルダコピーなら実行なし）:

```bash
npx skills add Apitory/agent-skills
```

またはスキルフォルダを、使っているエージェントのスキル置き場にコピーするだけです:

```bash
# Claude Code
cp -r skills/no-failure-loop ~/.claude/skills/

# Codex
cp -r skills/no-failure-loop ~/.codex/skills/
```

`SKILL.md` を読む他のエージェントでも、[`skills/no-failure-loop/SKILL.md`](skills/no-failure-loop/SKILL.md)
をスキル置き場に入れれば使えます。

## なぜ作ったか

うちのエージェントが同じ失敗を繰り返したり、未確認のまま「一致」と言ったりした
実体験への対症として作り、毎日実務で使っています。全部入りパックとは逆に、
1つの痛みに絞った小さい形です。

## ライセンス

[MIT](LICENSE)

---

作っているもの: [Apitory](https://apitory.com) — GitHubリポジトリを見張る台帳型アプリ群。
何かが黙って止まったままにならないように。
