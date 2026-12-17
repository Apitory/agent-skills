# Apitory Agent Skills（日本語版）

AIコーディングエージェント向けの、小さくて監査済みのスキル集です。
1スキル1つの痛み、Markdownのみ、スクリプトなし。

[English README](README.md)

## スキル一覧

| スキル | 内容 |
|---|---|
| [no-failure-loop](skills/no-failure-loop/SKILL.md) | 同じ失敗を繰り返すのを止める。同じ方法は2回まで。詰まったら公式ドキュメントとGitHubの既存解決策を探し、理由と制限を説明してから1回試し、うまくいったら記録する。委任時の指示文と「完了と言う前の点検」付き |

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
