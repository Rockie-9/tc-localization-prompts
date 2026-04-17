# 繁體中文在地化方法學 v4.0 · 提示詞套件

18 組提示詞，將 v4.0 方法學編碼為可執行提示詞。

**Live site:** https://translation-prompt-suite.vercel.app

## 三層結構

| 層 | 編號 | 範圍 |
|---|---|---|
| 語言品質 | P1–P8 | System prompt 基底 + EN↔TC 翻譯、審閱、回譯、雙語原創、UI、行銷 |
| 品牌聲音 | B1–B5 | Brand voice 編碼、strategic brief、voice audit、雙語對齊、整合文案 |
| 擴充套件 | A 系列 | 冗餘編輯、讀者模擬、競品區辨、精準改寫、跨通路整合 |

## 檔案結構

```
├── index.html                  # 主站 — 18 張提示詞卡 + 使用指南
├── methodology.html            # v4.0 方法學全文（壹至玖）
├── prompts.md                  # P1–P8 純文字版（可直接貼進任何 LLM）
├── tc-localization.skill       # Claude Skill 安裝包
├── vercel.json                 # 部署設定
└── README.md
```

## 使用方式

**網站：** 直接瀏覽，每張卡片有一鍵複製按鈕。

**Claude Skill：** 下載 `tc-localization.skill`，在 Claude Desktop 或 Claude.ai 的 Skills 設定安裝。安裝後所有 TC/EN 相關任務自動套用 v4.0 方法學。

**純文字版：** `prompts.md` 可貼進任何 system prompt 欄位（Claude、ChatGPT、Gemini 皆適用）。

## 授權

© 2026 NarraTect Advisory. All rights reserved. 本方法學與提示詞套件為 NarraTect Advisory 智慧財產，受著作權法保護。未經授權不得複製、散布或商業使用。授權、合作、重用請來信 rockway.lin@gmail.com。

---

Built with Claude. Phase 0 (public catalog). Phase 1 (diagnostic gallery) and beyond — see Rockie OS Consultancy Command Center in Notion for roadmap.
