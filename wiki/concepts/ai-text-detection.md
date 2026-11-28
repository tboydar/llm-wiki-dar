---
title: "AI 文字偵測：原理與侷限（AI Text Detection）"
type: concept
tags: [de-ai, ai-detection, gptzero, stylometry, llm]
status: stable
created: 2026-05-27
updated: 2026-11-28
sources:
  - raw/inbox/de-ai/awesome-humanize-tools.md
  - raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md
  - https://aclanthology.org/2025.acl-long.267/
  - https://aclanthology.org/2024.acl-long.674
aliases: [AI偵測, GPTZero, AI detector, ai content detection]
related:
  - wiki/topics/de-ai-writing.md
  - wiki/concepts/ai-writing-tells.md
  - wiki/concepts/humanizing-techniques.md
summary: >
  AI 文字偵測器的四類方法（perplexity、learned classifier、watermark、
  stylometry）、準確度、脆弱性，以及為什麼不能只靠工具判斷。
---

# AI 文字偵測：原理與侷限（AI Text Detection）

**AI 偵測器猜「這段文字是不是機器寫的」，但它們並不可靠**——錯誤率不低、對
改寫脆弱、對沒見過的模型失準。理解偵測原理，才知道 [[wiki/concepts/humanizing-techniques.md]]
哪些改法治標、哪些治本 `[raw/inbox/de-ai/awesome-humanize-tools.md]`。

## 四類偵測方法

### 1. Zero-shot（perplexity / burstiness）
量化文字對某個 LLM 的「意外程度」。AI 文字 perplexity 低（太好預測）、burstiness
低（句長與複雜度太均勻）。代表：GPTZero 的部分機制、ZeroGPT。
**弱點**：改寫、調節奏、換模型就能大幅移動分數。

### 2. Learned classifier（學習型分類器）
用大量「人寫 vs AI 寫」樣本訓練的模型，學出更抽象的判別特徵。代表：
Grammarly、Originality.ai、GPTZero 的分類器部分。
**這是表面去味過不了的那道牆**——換幾個字、砍 em dash 沒用
`[raw/inbox/de-ai/awesome-humanize-tools.md]`。

### 3. Watermarking（浮水印）
生成時就在 token 選擇上嵌入統計訊號，事後可驗。只對「有加浮水印的模型輸出」
有效，對一般文字無能為力。

### 4. Stylometry（文體計量）
分析語法與修辭風格的分佈差異。研究顯示 LLM 在語法與修辭風格上與人類有可測量
的系統差異，且不同 chatbot 分佈不同。

## 準確度與脆弱性（來自文獻）

- **偵測器對改寫脆弱**：paraphrasing、空格改動、以及訓練時沒見過的模型都會讓
  偵測器失準（Dugan et al. 2024, RAID benchmark）
  `[https://aclanthology.org/2024.acl-long.674]`。
- **人比工具準，但有前提**：重度使用 ChatGPT 的人判斷正確率約 90%
  （Russell et al. 2025）——但這也意味**每標記 10 篇就可能誤告 1 人**。
  不常用 LLM 的人只比隨機猜好一點 `[https://aclanthology.org/2025.acl-long.267/]`。

## 三個實務結論

1. **不要只靠偵測工具**：GPTZero 等雖比隨機好，但錯誤率不容忽視，不能取代
   人的判斷 `[raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md]`。
2. **表面去味只騙得過 zero-shot**：降 perplexity 的改寫過不了 learned classifier。
   要更進一步需 cross-model paraphrase、base-model 重寫、人工編輯。
3. **別把「去味」當終點**：Wikipedia 特別警告——只修表面特徵會讓偵測更難，但
   深層問題（幻覺引用、無來源、中立性）還在。真正要處理的是那些
   `[raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md]`。

## 一個反思

有評論指出：大家忙著審問 em dash 和特定字，反而讓謹慎的真人作者對自己的句法
變得神經質，而真正空洞、機器味十足的內容照樣溜過去
`[raw/inbox/de-ai/awesome-humanize-tools.md]`。偵測與去味都應回到**內容品質**本身。

## 與其他概念的關係

- [[wiki/topics/de-ai-writing.md]] — 上層主題
- [[wiki/concepts/ai-writing-tells.md]] — 偵測器利用的特徵
- [[wiki/concepts/humanizing-techniques.md]] — 哪些改法能移動哪類偵測器

## 參考資料

- [Russell et al. 2025 (ACL) — arXiv:2501.15654](https://aclanthology.org/2025.acl-long.267/)
- [Dugan et al. 2024 (ACL) RAID — arXiv:2405.07940](https://aclanthology.org/2024.acl-long.674)
- 素材：[raw/inbox/de-ai/awesome-humanize-tools.md](../../raw/inbox/de-ai/awesome-humanize-tools.md)
