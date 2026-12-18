# Apitory Agent Skills（繁體中文版）

讓你的 AI 在一項工作上變得更聰明的小零件。不含任何危險程式，也沒有把你的資訊送到任何地方的指示。如果不放心，安裝前請先讓你的 AI 讀一讀，確認是否安全。祝你 AI 生活愉快！

和 AI 一起改善你工作的工具。做事的是你的 AI，這些零件教它怎麼做。

[English README](README.md)

## 乾淨設計

- **只有 Markdown。** 沒有腳本，也沒有可執行程式。建議的指令只有唯讀的一覽查詢。
- **無遙測、無資料傳送。** 沒有任何指示會把你的資料送到 Apitory 或其他地方（你明確確認的外部操作除外）。讀取來源時——搜尋、開啟頁面、一覽查詢——該查詢本身會送到對應的服務。
- **不碰憑證。** 沒有讀取、要求、儲存或輸入憑證的指示。遇到登入牆時，skill 會停下來並回報。
- **預設唯讀。** 刪除、合併、傳送、提交或付款，都必須先取得人類的明確確認。
- **標明授權與出處。** 全部採用 MIT。若 skill 受到既有作品啟發，會在一行內標明出處與其授權。
- **刻意做小。** 一個 skill 只處理一項工作，最多 80 行。短到可以在信任之前先讀完整份。

## 安裝

```bash
npx skills add Apitory/agent-skills
```

```bash
cp -r skills/no-failure-loop ~/.claude/skills/
cp -r skills/no-failure-loop ~/.codex/skills/
```

## Skill 一覽

完整一覽請見[英文版 README](README.md)。

## 授權

[MIT](LICENSE) — [Apitory](https://apitory.com)
