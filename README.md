# 前端網站上線檢查

`frontend-launch-checklist` 是繁體中文的 Codex Skill，可用於設計稿評審、網站實測及發版驗收。共 32 項，每項都有檢查方法，回報會附上證據、修正建議與複驗方式。

- [原始 20 項](skills/frontend-launch-checklist/references/checklist.md)保留原圖的項目名稱與順序，涵蓋隱私、表單、追蹤、收費、行銷、無障礙、素材授權和資料權利。
- [擴充 12 項](skills/frontend-launch-checklist/references/frontend-quality.md)補上版面、響應式、頁尾與文件導覽、互動狀態、動畫、效能、多語系與發版回歸。
- [參考來源](skills/frontend-launch-checklist/references/sources.md)收錄原始清單出處、GitHub 專案、技術標準與法規查核入口。

## 在 Codex 使用

將 [整個 skill 資料夾](skills/frontend-launch-checklist/)放進專案的 `.agents/skills/` 或使用者的 `~/.agents/skills/`，並保留其目錄結構。也可直接開啟 [SKILL.md](skills/frontend-launch-checklist/SKILL.md) 閱讀檢查流程。安裝路徑及載入方式見 [Codex Skills 文件](https://learn.chatgpt.com/docs/build-skills)。

> 用 $frontend-launch-checklist 完整審查這個網站的 Preview。實測桌機、手機和鍵盤，先列出最影響使用者的問題，再逐項附上證據。

> 用 $frontend-launch-checklist 只檢查首頁的手機版、頁尾和文件導覽，順著連結確認實際落點。

結果使用「通過」「需修正」「待驗證」「不適用」四種狀態。只有設計稿時，可以先評估可見的設計問題，並記下需要可操作版本才能驗證的項目。
