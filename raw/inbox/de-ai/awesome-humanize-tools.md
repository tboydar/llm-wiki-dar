# 素材：去 AI 味 / humanize 工具與資源清單（awesome 蒐集）

- 蒐集日期：2026-05（研究用途）
- 性質：GitHub 專案、agent skill、部落格指南的清單。多數 humanizer 專案
  「不保證」能騙過外部偵測器，定位是改善文風與可讀性。

## Agent Skills（研究導向、推薦）

- harshaneel/humanize — https://github.com/harshaneel/humanize
  「Best static AI text humanizer」。兩個 LLM-agnostic skill：humanize（改寫）
  與 ai-check（鑑識評分）。9 個 humanization levers，引用 50+ 篇同儕審查文獻
  （至 2026-04）。純規則、無執行期依賴。支援 Claude Code / Codex / ChatGPT /
  Gemini / Cursor / Aider / OpenCode / Continue / Copilot。
  誠實說明「rule-based 的天花板」：surface rewrite 能降 perplexity 類偵測分數，
  但過不了學習型分類器（Grammarly, GPTZero），需搭配 cross-model paraphrase、
  base-model rewrite、人工編輯。

- blader/humanizer — https://github.com/blader/humanizer/blob/main/SKILL.md
  基於 Wikipedia「Signs of AI writing」。核心原則：改寫但不改變意思、不捏造
  事實、比對使用者寫作樣本（writing sample 優先於通用規則）、只在合適文體才
  加個性。內容 pattern 分類清楚（inflated claims、name-dropping 等）。

- Shirhussain/humanize — https://github.com/Shirhussain/humanize
  兩模式 + register awareness + voice calibration + deterministic linter
  （對任意文字打「AI-pattern 密度」分數）。支援 Claude Code / Cursor /
  Copilot / Codex。強調「寫的時候就去味」而非事後補救。

- haidrrrry/humanize-ai-writing — https://github.com/haidrrrry/humanize-ai-writing
  免費 anti-AI-slop system prompt & skill。禁 AI tells（delve, tapestry,
  "not just X but Y", em-dash 過度）。支援 ChatGPT / Claude / Gemini / Grok / Kimi。

- humanizerai/agent-skills — https://github.com/humanizerai/agent-skills
  Claude Code / Codex 的 skill，偵測 + humanize。

## 程式庫 / CLI 工具

- ksanyok/TextHumanize — https://github.com/ksanyok/TextHumanize
  100% 離線、25 語言、零依賴。PHANTOM / ASH 演算法。Python/PHP/TypeScript。
  明說「不保證過外部偵測器」，只改善風格、可讀性、內部風險訊號。

- xszcs546/ai-text-humanizer — https://github.com/xszcs546/ai-text-humanizer
  humanizer 合集（含 detector bypass 分析）。

- samrand96/Undetectable-AI — https://github.com/samrand96/Undetectable-AI
  改寫 docx；翻譯、humanize、文法修正、內容評估。

- 10Nates/Humanlike-AI-Chat — https://github.com/10Nates/Humanlike-AI-Chat
  終端 LLM UI，研究如何繞過 AI 文字偵測。

- ADEMOLA200/Humanize-AI — https://github.com/ADEMOLA200/Humanize-AI
  宣稱可繞過 Originality.ai / GPTZero / Turnitin（宣稱性質，需存疑）。

## 指南 / 部落格（判讀 AI 味的參考）

- Wikipedia:Signs of AI writing — 領域黃金標準（見另一份素材）
- FlowingData — Signs of AI writing on Wikipedia
  https://flowingdata.com/2025/10/20/signs-of-ai-writing-on-wikipedia/
- Proofed — AI Editing Checklist: How We Edit AI Drafts
  https://proofed.com/knowledge-hub/ai-editing-checklist-how-to-spot-and-fix-ai-writing-patterns/
- humanizeai.com — Wikipedia's Signs of AI Writing（含「機械套用會反效果」的批評）
  https://humanizeai.com/blog/wikipedias-signs-of-ai-writing-list-plus-a-prompt-you-can-turn-into-a-skill/
- Medium — The 5 Most Prevalent AI Writing Tells
  https://medium.com/activated-thinker/the-5-most-prevalent-ai-writing-tells-...
  重點反思：大家忙著審問 em dash，真正空洞的 AI 內容反而溜過去了。

## 學習資源（AI 文字偵測的學術基礎）

- Russell, Karpinska, Iyyer 2025（ACL）— 常用 ChatGPT 的人是準確的偵測者
  https://aclanthology.org/2025.acl-long.267/ arXiv:2501.15654
- Dugan et al. 2024（ACL）— RAID：偵測器穩健性 benchmark
  https://aclanthology.org/2024.acl-long.674 arXiv:2405.07940
- 偵測方法分類：zero-shot（perplexity/burstiness）、learned classifier、
  watermarking、hybrid、stylometry。

## 倫理與定位提醒

- 「去 AI 味」有兩種正當用途與一種灰色用途：
  1. 正當：改善 AI 初稿的可讀性、找回作者聲音、去掉空洞套話（editorial）
  2. 正當：確保內容符合平台/百科的中立與品質標準
  3. 灰色：純為「騙過偵測器」（學術誠信、平台政策風險）
- 多數嚴肅專案都聲明「不保證繞過偵測器」，且強調不可捏造事實。
