---
title: "去 AI 味（De-AI / Humanizing AI Writing）"
type: topic
tags: [de-ai, writing, humanize, ai-detection, llm]
status: stable
created: 2026-05-27
updated: 2026-05-27
sources:
  - raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md
  - raw/inbox/de-ai/word-frequency-research.md
  - raw/inbox/de-ai/awesome-humanize-tools.md
  - https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
related:
  - wiki/concepts/ai-writing-tells.md
  - wiki/concepts/humanizing-techniques.md
  - wiki/concepts/ai-text-detection.md
  - wiki/tools/humanize-skills.md
aliases: [去AI味, 降AI, humanize, de-ai, 去除AI痕跡]
summary: >
  聚合「去 AI 味」的三個面向：辨識 AI 寫作特徵、改寫成人味、以及 AI 偵測的
  原理與侷限，並收錄 awesome 工具與資源。
---

# 去 AI 味（De-AI / Humanizing AI Writing）

**主題概述**：「去 AI 味」是把 AI 生成或協助的文字，改寫成讀起來像真人所寫的
過程——去掉套話、找回具體細節與作者聲音。它不是「換掉幾個字」的表面工程，而是
牽涉到辨識特徵、實際改寫、以及理解偵測機制三件事。

這個主題把三個 concept 聚在一起，因為它們互為表裡：**要去味，先要認得味
（tells）；改寫時要知道改什麼（techniques）；而判斷改得夠不夠、以及為什麼有些
改法治標不治本，得懂偵測原理（detection）。**

## 為什麼會有「AI 味」？

根本原因是 [regression to the mean（回歸平均）](wiki/concepts/ai-writing-tells.md)：
LLM 用統計猜下一個字，傾向產出對最多情況都適用的最可能結果，因此把具體、罕見、
細膩的事實，換成通用、正面、聽起來重要的描述。結果是文字同時變得**更不具體**又
**更誇大**——這正是「AI 味」的來源，也是最可靠的偵測線索
`[raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md]`。

## 核心概念

- [[wiki/concepts/ai-writing-tells.md]] — AI 寫作的典型特徵（tells），依 Wikipedia
  「Signs of AI writing」分類
- [[wiki/concepts/humanizing-techniques.md]] — 把 AI 文字改寫成人味的具體技巧
- [[wiki/concepts/ai-text-detection.md]] — AI 偵測器的原理、準確度與侷限

## 工具與資源

- [[wiki/tools/humanize-skills.md]] — awesome 清單：agent skills、CLI 工具、
  指南、學術基礎

## 三個關鍵前提（避免踩雷）

1. **特徵是「訊號」不是「規則」**：Wikipedia 的清單是描述性觀察，不是禁用字。
   Mark Twain 每千字用 10.13 個 em dash、GPT-4.1 用 10.62 個——機械式禁用只會
   把真人的聲音也抹掉 `[raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md]`。
2. **表面去味過不了學習型偵測器**：改字、調節奏能降低 perplexity 類偵測分數，
   但騙不過 learned classifier（見 [[wiki/concepts/ai-text-detection.md]]）。
3. **不可捏造事實**：所有嚴肅的 humanizer 專案都堅持「改寫不改意思、不新增
   未經來源的事實」`[raw/inbox/de-ai/awesome-humanize-tools.md]`。

## 倫理定位

去 AI 味有兩種正當用途（改善可讀性/找回聲音、符合平台品質標準）與一種灰色用途
（純為騙過偵測器，涉及學術誠信與平台政策風險）。本知識庫聚焦前兩者
`[raw/inbox/de-ai/awesome-humanize-tools.md]`。

## 時間線

- 2022-11-30 — ChatGPT 公開；此前文字幾乎不可能是 AI 生成（人類寫作的鐵證）
- 2023 — chatbot 偏好字（delve, tapestry...）在網路上開始尖峰（Pew）
- 2024 — em dash 使用率陡升；「delves」在學術寫作達趨勢預測值的 28.2 倍
- 2025 — ChatGPT 的 delve 使用驟降；Wikipedia 成立 WikiProject AI Cleanup 清單
- 2025 起 — 大量 humanize agent skill 出現，多數誠實聲明「不保證過偵測器」

## 開放問題

- 中文語境的「AI 味」有沒有嚴謹的量化研究？（目前找到的多是工具行銷文）
- 學習型偵測器的天花板，除了 cross-model paraphrase 還有什麼實務解？

## 延伸閱讀

- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [Pew Research — AI-favored words spike](https://www.pewresearch.org/chart/key-words-and-punctuation-favored-by-ai-has-spiked-since-the-release-of-chatgpt/)
