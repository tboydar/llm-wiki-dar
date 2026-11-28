---
title: "AI 寫作特徵（AI Writing Tells）"
type: concept
tags: [de-ai, ai-detection, writing, llm]
status: stable
created: 2026-05-27
updated: 2026-11-28
sources:
  - raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md
  - raw/inbox/de-ai/word-frequency-research.md
  - https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
aliases: [AI味, AI tells, signs of ai writing, AI寫作痕跡]
related:
  - wiki/topics/de-ai-writing.md
  - wiki/concepts/humanizing-techniques.md
  - wiki/concepts/ai-text-detection.md
summary: >
  AI 生成文字的典型特徵清單，依 Wikipedia「Signs of AI writing」分為內容、
  語言、標點、對話殘留、標記、引用六類；特徵是訊號不是規則。
---

# AI 寫作特徵（AI Writing Tells）

**AI 生成的文字有一組可辨識的風格「指紋」**——過度強調重要性、愛用特定詞彙、
公式化的標點與結構。這些是 [regression to the mean](#根本原因回歸平均) 的外顯，
可用來判斷文字是否為 AI 所寫，也是「去 AI 味」要對付的對象
`[raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md]`。

> **關鍵前提**：這些是**訊號（signs）不是規則**。人類寫作也會出現這些特徵，
> 因為 LLM 就是學人類文本。單一特徵幾乎沒有診斷力，要**多個特徵同時出現**才有
> 意義。機械式禁用會把真人的聲音一起抹掉。

## 根本原因：回歸平均

LLM 用統計方式猜下一個字，傾向產出「對最多情況都適用」的最可能結果，因此把
具體、罕見、細膩的事實，換成通用、正面、聽起來重要的描述。原本「第一個火車
連結器的發明人」會變成「產業界的革命性巨擘」——**同時變得更不具體又更誇大**。
這是所有其他特徵的源頭 `[raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md]`。

## 六大類特徵

### 1. 內容層（Content）

- **過度強調象徵、遺產、重要性**：stands/serves as、is a testament to、
  plays a pivotal/vital role、underscores its importance、key turning point、
  indelible mark、deeply rooted
- **靠列媒體證明知名度**：independent coverage、national media outlets、
  maintains an active social media presence
- **膚淺分析**：用現在分詞（-ing）片語硬掛意義——highlighting、emphasizing、
  showcasing、reflecting、contributing to。**主詞是事實/事件而非人時**最可疑
  （事實不會「highlight」東西）
- **推銷式語言**：nestled、in the heart of、boasts a、stunning natural beauty、
  continues to captivate、enduring legacy
- **說教式免責**：it's important to note、may vary
- **公式化結尾**：In summary / In conclusion / Overall；「Despite its...
  faces several challenges...」+「Future Outlook」段落

### 2. 語言與文法（Language）

- **AI 詞彙**：delve（2025 前）、crucial、robust、seamless、leverage、tapestry、
  realm、landscape、intricate、multifaceted、underscore、vibrant、foster、
  showcase、align with。**它們常一起出現**——一兩個沒事，一次冒出一堆才是強訊號
- **否定平行**：Not only ... but ...；It's not just X, it's Y
- **否定列舉**：no ..., no ..., just ...
- **三的法則**：形容詞、形容詞、形容詞；短語、短語、和短語
- **模糊歸因**：Industry reports、Observers have cited、Some critics argue
- **過度同義詞變化**：因 repetition penalty，同一對象反覆換稱呼
- **假範圍**：from ... to ...，但兩端不在同一尺度上（純修辭、無實義）
- **段落標題用 Title Case**

### 3. 標點與格式（Punctuation & Formatting）

- **過度粗體**、**inline-header 垂直清單**（項目 + 粗體小標 + 冒號 + 描述）
- **em dash（—）過度**：用在人類會用逗號/括號的地方，方式公式化
- **emoji** 裝飾標題與項目
- **彎引號與彎撇號**（"..." '...'），尤其混用時

### 4. 對話殘留（本該給使用者看的）

- I hope this helps、Certainly!、You're absolutely right!、Would you like...
- as of my last knowledge update、based on available information
- as an AI language model、I'm sorry
- 未填的佔位文字：[Entertainer's Name]、access-date=2025-XX-XX

### 5. 標記語言殘留（Markup）— 最硬的證據

- LLM 慣用 Markdown 而非目標平台語法
- ChatGPT 特有殘留：`citeturn0search0`、`:contentReference[oaicite:0]{index=0}`、
  `oai_citation`、`({"attribution":{"attributableIndex":"X-Y"}})`
- URL 帶 `utm_source=openai` 或 `utm_source=chatgpt.com`

### 6. 引用（Citations）— 最嚴重的問題

- 虛構/幻覺參考文獻、壞掉的外部連結（404）、無效 DOI / ISBN checksum
- 這類是「表面特徵指向的深層問題」，比排版問題嚴重得多

## 量化證據（別把清單當禁用字）

在 407 個「AI 風格字」中，只有 23 個的超額頻率達 5 倍以上；"delves" 是極端
異常值（2024 學術寫作達趨勢預測值的 28.2 倍），多數 AI 字沒那麼誇張
`[raw/inbox/de-ai/word-frequency-research.md]`。這說明特徵有強弱之分，判讀要看
**密度與共現**，不是抓單字。

## 無效指標（別拿來當證據）

完美文法、「呆板/機械」的文風、花俏學術用字、書信體、連接詞——這些**不是**
可靠的 AI 訊號，甚至可能指向反面 `[raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md]`。

## 與其他概念的關係

- [[wiki/topics/de-ai-writing.md]] — 上層主題
- [[wiki/concepts/humanizing-techniques.md]] — 認得特徵後怎麼改
- [[wiki/concepts/ai-text-detection.md]] — 這些特徵如何被偵測器利用

## 參考資料

- [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- 素材：[raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md](../../raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md)
