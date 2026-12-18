# Apitory Agent Skills（日本語版）

AIコーディングエージェント向けの、小さくて監査済みのスキル集です。
1スキル1つの痛み、Markdownのみ、スクリプトなし。

[English README](README.md)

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

## インストール

skills CLI で:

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

## 監査メモ

このリポジトリのスキルは、公開前に必ず点検しています。

- 中身: Markdownのみ。実行コードなし
- 外部送信: なし。テレメトリなし
- 認証情報: 読まない、求めない、保存しない
- ファイル: スキル自体が削除・変更することはない。エージェントへの指示文のみ

## ライセンス

[MIT](LICENSE)

---

作っているもの: [Apitory](https://apitory.com) — GitHubリポジトリを見張る台帳型アプリ群。
何かが黙って止まったままにならないように。
