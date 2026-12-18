# Apitory Agent Skills（日本語版）

AIコーディングエージェント向けの、小さくて監査済みのスキル集です。
1スキル1つの痛み、Markdownのみ、スクリプトなし。

[English README](README.md)

## スキル一覧

| スキル | 内容 |
|---|---|
| [no-failure-loop](skills/no-failure-loop/SKILL.md) | 同じ失敗を繰り返すのを止める。同じ方法は2回まで。詰まったら公式ドキュメントとGitHubの既存解決策を探し、理由と制限を説明してから1回試し、うまくいったら記録する。委任時の指示文と「完了と言う前の点検」付き |
| [flaky-test-ledger](skills/flaky-test-ledger/SKILL.md) | CI履歴から本当にflakyなテストを見つけ、失敗回数と再実行で無駄になった時間で順位付けする。証拠が先、隔離は最後 |
| [dependabot-triage](skills/dependabot-triage/SKILL.md) | 溜まったDependabot／Renovate PRを、リスクと手間で分けて安全なマージ順に並べる。並べるだけで、勝手にマージしない |
| [stale-pr-ledger](skills/stale-pr-ledger/SKILL.md) | レビュー待ちで止まっているPRと、待ち先・待ち日数を一覧化し、待ち時間順に並べる。責めるのではなく待ちを名指しする |
| [find-agent-skills](skills/find-agent-skills/SKILL.md) | やりたいことに合う既存skillを探し、入れる前にライセンス・長さ・安全性を確認する。人気と確認済みは別物 |
| [duty-roster-ledger](skills/duty-roster-ledger/SKILL.md) | メンバー・期間・制約から当番表を作り、各人の負担を数えて空席と偏りを名指しする |
| [issue-triage-ledger](skills/issue-triage-ledger/SKILL.md) | 溜まったissueを、待ち先・待ち日数・次の一手の台帳にする。読んで並べるだけ、勝手に閉じない |
| [safe-browser-check](skills/safe-browser-check/SKILL.md) | Webページを読み取り専用で、事前に述べた期待と照らして確認し証拠を残す。見るだけで、ログイン・送信・購入はしない |
| [airtable-base-health](skills/airtable-base-health/SKILL.md) | Airtableのエクスポートから重複・空欄・古いレコードを数えて健康度を出す。数えるだけで、編集しない |
| [hubspot-portal-cleanup](skills/hubspot-portal-cleanup/SKILL.md) | HubSpotのエクスポートから重複・滞留・未使用プロパティの掃除候補を台帳化する。候補を出すだけで、削除・マージしない |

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
