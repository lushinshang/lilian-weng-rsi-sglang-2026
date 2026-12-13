# 當 AI 開始協助研究，誰來判斷研究的方向？— Lilian Weng SGLang Summit 2026 深度導讀

本目錄收錄 Lilian Weng 於 SGLang Summit 2026 與史丹佛教授 Christos Kozyrakis 對談的繁體中文深度導讀、完整 13 章節非官方繁中譯文，以及中英雙語同步字幕播放器。

## 製作聲明與模型分工

> 本導讀的分析、撰稿、翻譯、查證與概念插圖均由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

- **素材閱讀與多模型獨立查證**：AGY、Codex（`gpt-6.1-terra`）、Claude Sonnet 分別核對 *Lil'Log* 部落格原文、SGLang Summit 議程、OpenAI／Anthropic 內部研究加速報告、Google DeepMind IMO 報告與 METR 獨立研究，記錄於 [research/source-ledger.md](research/source-ledger.md)。
- **主控撰稿與審稿**：Codex（`gpt-6.1-terra`）統合撰稿；Claude Sonnet 獨立事實與結構審稿；Claude Opus 執行 `editor-in-chief` 總編潤稿與重點標示（紀錄於 [research/editor_pass.md](research/editor_pass.md)）。
- **逐句字幕與譯文**：AGY 批次初譯（319 句）、Claude Sonnet 逐 13 章精修、Claude Opus 跨章統一審查（紀錄於 [research/unified_review.md](research/unified_review.md)）。兩者皆基於機器字幕，未對照原音逐字校對。
- **視覺圖表**：5 組雙版動態 SVG（取代 Mermaid，100% 離線可用並支援 `prefers-reduced-motion`）與 2 組由 Codex `imagegen` 生成的雙比例無字概念插圖。

## 檔案清單

- [lilian-weng-rsi-sglang-2026.md](lilian-weng-rsi-sglang-2026.md) — 深度導讀主文（Markdown）
- [index.html](index.html) — 深度導讀獨立網頁（含 `.gh-ui` 純 CSS 互動索引）
- [translation-zh.html](translation-zh.html) — 13 章完整非官方繁中譯文頁
- [player.html](player.html) — 中英雙語同步字幕播放器
- 概念插圖（16:9 + 9:16）：[illustration-paths-16x9.png](images/illustration-paths-16x9.png)、[illustration-learning-16x9.png](images/illustration-learning-16x9.png)（及對應 `-9x16.png`）
- 雙版動態 SVG（桌機 + 手機）：`fig-rsi-paths-zh`、`fig-capability-gap-zh`、`fig-harness-loop-zh`、`fig-eval-layers-zh`、`fig-real-learning-zh`

## 原始資料與重要來源

- **原影片**：[Lilian Weng on Recursive Self-Improvement & the Future of AI Research | SGLang Summit 2026](https://www.youtube.com/watch?v=un-SX0Egcb8)（LMSYS Org Official，2026-11-12 錄製、2026-12-02 上傳，33 分 37 秒）
- **本地原始字幕**：`transcription/Lilian_Weng_on_Recursive_Self-Improvement_&_the_Future_of_AI_Research__SGLang_Summit_2026_un-SX0Egcb8.srt`
- **講者一手文章**：[Harness Engineering for Self-Improvement (2026-07-04)](https://lilianweng.github.io/posts/2026-07-04-harness/)
- **對照研究**：[OpenAI: The view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/)｜[Anthropic: When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement)｜[METR 開發者隨機試驗](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

## 交付狀態

- **已發布（2026-12-13）**
  - 公開網址：https://lushinshang.github.io/lilian-weng-rsi-sglang-2026/
  - GitHub Repository：https://github.com/lushinshang/lilian-weng-rsi-sglang-2026
  - 譯文與播放器：[全文譯本](https://lushinshang.github.io/lilian-weng-rsi-sglang-2026/translation-zh.html)｜[雙語同步播放器](https://lushinshang.github.io/lilian-weng-rsi-sglang-2026/player.html)
