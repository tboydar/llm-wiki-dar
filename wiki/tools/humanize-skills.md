---
title: "去 AI 味工具與資源（Awesome Humanize / De-AI）"
type: tool
tags: [de-ai, humanize, tools, awesome, agent-skill]
status: stable
created: 2026-05-27
updated: 2026-11-28
sources:
  - raw/inbox/de-ai/awesome-humanize-tools.md
  - https://github.com/harshaneel/humanize
  - https://github.com/blader/humanizer
related:
  - wiki/topics/de-ai-writing.md
  - wiki/concepts/humanizing-techniques.md
  - wiki/concepts/ai-text-detection.md
aliases: [awesome-humanize, de-ai tools, humanize skills]
summary: >
  去 AI 味的 awesome 清單：agent skills、CLI/程式庫、判讀指南、學術基礎，
  附各自定位與「是否宣稱能過偵測器」的誠實標註。
---

# 去 AI 味工具與資源（Awesome Humanize / De-AI）

**做什麼用**：把 AI 文字改寫成人味、或鑑識文字是否為 AI 生成。多數嚴肅專案
**不保證**能騙過外部偵測器，定位是改善文風與可讀性
`[raw/inbox/de-ai/awesome-humanize-tools.md]`。

> 挑選原則：優先研究導向、開源、誠實標註侷限的專案。宣稱「保證繞過所有偵測器」
> 的通常需存疑（見 [[wiki/concepts/ai-text-detection.md]] 的天花板說明）。

## 🥇 Agent Skills（推薦，可裝進 Claude Code / Codex / Cursor 等）

| 專案 | 特點 | 定位 |
|------|------|------|
| [harshaneel/humanize](https://github.com/harshaneel/humanize) | 9 個 humanization levers、引用 50+ 篇文獻、含 `ai-check` 鑑識 skill、純規則零依賴 | 研究最扎實，誠實談規則式天花板 |
| [blader/humanizer](https://github.com/blader/humanizer) | 基於 Wikipedia「Signs of AI writing」、比對作者寫作樣本、不捏造事實 | 原則清楚、內容 pattern 分類完整 |
| [Shirhussain/humanize](https://github.com/Shirhussain/humanize) | 兩模式 + 語域感知 + 聲音校準 + deterministic linter（AI 密度評分） | 強調「寫的時候就去味」 |
| [haidrrrry/humanize-ai-writing](https://github.com/haidrrrry/humanize-ai-writing) | 免費 anti-slop system prompt，禁 delve/tapestry/"not just X but Y" | 支援 ChatGPT/Claude/Gemini/Grok/Kimi |
| [humanizerai/agent-skills](https://github.com/humanizerai/agent-skills) | 偵測 + humanize，Claude Code / Codex | — |

### 安裝範例（harshaneel/humanize，Claude Code）

```bash
git clone https://github.com/harshaneel/humanize.git
mkdir -p ~/.claude/skills
cp -R humanize/humanize humanize/ai-check ~/.claude/skills/
# 或一次裝到 Claude / Codex / agents 三處：
cd humanize && ./install.sh all
```

## 🛠️ CLI / 程式庫

| 專案 | 特點 |
|------|------|
| [ksanyok/TextHumanize](https://github.com/ksanyok/TextHumanize) | 100% 離線、25 語言、零依賴、Python/PHP/TS；明說不保證過偵測器 |
| [xszcs546/ai-text-humanizer](https://github.com/xszcs546/ai-text-humanizer) | humanizer 合集，含 detector bypass 分析 |
| [samrand96/Undetectable-AI](https://github.com/samrand96/Undetectable-AI) | 改寫 docx：翻譯、humanize、文法修正 |
| [10Nates/Humanlike-AI-Chat](https://github.com/10Nates/Humanlike-AI-Chat) | 終端 LLM UI，研究繞過偵測 |
| [ADEMOLA200/Humanize-AI](https://github.com/ADEMOLA200/Humanize-AI) | ⚠️ 宣稱過 GPTZero/Turnitin（宣稱性質，存疑） |

## 📖 判讀指南（怎麼認出 AI 味）

- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) — **黃金標準**
- [Proofed — AI Editing Checklist](https://proofed.com/knowledge-hub/ai-editing-checklist-how-to-spot-and-fix-ai-writing-patterns/)
- [FlowingData — Signs of AI writing on Wikipedia](https://flowingdata.com/2025/10/20/signs-of-ai-writing-on-wikipedia/)
- [humanizeai.com — 機械套用清單會反效果的批評](https://humanizeai.com/blog/wikipedias-signs-of-ai-writing-list-plus-a-prompt-you-can-turn-into-a-skill/)

## 🎓 學術基礎（偵測與字頻研究）

- Russell, Karpinska, Iyyer 2025 (ACL) — 常用 ChatGPT 的人是準確偵測者，arXiv:2501.15654
- Dugan et al. 2024 (ACL) — RAID 偵測器穩健性 benchmark，arXiv:2405.07940
- Kobak et al. 2025 (Science Advances) — 生醫論文的超額字頻
- Juzek & Ward 2025 (COLING) — 為何 ChatGPT 這麼愛 delve，arXiv:2412.11385
- [Pew Research — AI 偏好字尖峰](https://www.pewresearch.org/chart/key-words-and-punctuation-favored-by-ai-has-spiked-since-the-release-of-chatgpt/)

## ⚠️ 踩雷紀錄 / 小技巧

- ⚠️ **別把特徵清單當禁用字**：機械式全刪會抹掉真人聲音（見 [[wiki/concepts/ai-writing-tells.md]]）
- ⚠️ **表面 humanizer 過不了學習型偵測器**（見 [[wiki/concepts/ai-text-detection.md]]）
- 💡 有作者寫作樣本時，**樣本優先於通用規則**——先學語感再改
- 💡 `ai-check` 類 linter 適合當「改寫後自檢」，不要當「唯一裁判」
- 💡 中文去 AI 味目前缺嚴謹研究，找到的多是工具行銷文，語感參考即可

## 替代品 / 相關

- [[wiki/concepts/humanizing-techniques.md]] — 不裝工具也能手動去味的技巧
- [[wiki/tools/claude-code.md]] — 這些 skill 主要跑在的 harness

## 參考

- 素材：[raw/inbox/de-ai/awesome-humanize-tools.md](../../raw/inbox/de-ai/awesome-humanize-tools.md)
