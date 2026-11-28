---
title: "去 AI 味的改寫技巧（Humanizing Techniques）"
type: concept
tags: [de-ai, humanize, writing, editing, llm]
status: stable
created: 2026-05-27
updated: 2026-11-28
sources:
  - raw/inbox/de-ai/awesome-humanize-tools.md
  - raw/inbox/de-ai/wikipedia-signs-of-ai-writing.md
  - https://github.com/blader/humanizer/blob/main/SKILL.md
  - https://github.com/harshaneel/humanize
aliases: [humanize, 降AI, 去味技巧, humanization levers]
related:
  - wiki/topics/de-ai-writing.md
  - wiki/concepts/ai-writing-tells.md
  - wiki/concepts/ai-text-detection.md
  - wiki/tools/humanize-skills.md
summary: >
  把 AI 文字改寫成人味的具體做法：保留事實、比對作者聲音、砍套話、還原具體
  細節、打破均勻節奏；表面改寫的效果有天花板。
---

# 去 AI 味的改寫技巧（Humanizing Techniques）

**去 AI 味的核心是「還原具體、找回聲音、砍掉套話」**，而不是把某些字換成
同義詞。真正有效的改寫改的是**資訊密度與節奏**，不是表面詞彙
`[raw/inbox/de-ai/awesome-humanize-tools.md]`。

## 三條不可違反的底線

1. **保留每一個事實**：可以縮短、擴寫、合併、拆段，但資訊不能丟。
2. **不捏造事實**：不新增來源沒有的名字、數字、日期、引用。缺細節就問，或改用
   更簡單的句子。（虛構化寫作例外——編造細節本來就是任務）
3. **配合文體聲音**：正式/口語/技術各有語域，只在合適時才加個性
   `[https://github.com/blader/humanizer/blob/main/SKILL.md]`。

## 若有作者寫作樣本：樣本優先

拿到使用者自己的舊文時，**先分析再改寫**：讀出它的句長、用字、段落開頭、標點、
慣用語、轉折方式，然後模仿這些習慣。**寫作樣本的優先權高於任何通用規則**——
如果樣本本來就常用 em dash，就保留同樣的頻率，別套用「禁 em dash」
`[https://github.com/blader/humanizer/blob/main/SKILL.md]`。

## 對症下藥：針對每類特徵的改法

對照 [[wiki/concepts/ai-writing-tells.md]] 的六類特徵：

### 砍掉「膨脹重要性」
- 刪掉 stands as a testament、plays a pivotal role、underscores its importance
- 把「產業界的革命性巨擘」還原成具體事實：「發明了第一個火車連結器」
- 例：`marking a pivotal moment in the evolution of...` → 直接陳述發生了什麼

### 拆掉「膚淺分析」的分詞尾巴
- 刪掉句尾的 highlighting/emphasizing/showcasing/reflecting 片語
- 若那句分析有實質，就補上真正的來源與內容；沒有就整句刪

### 打破公式化結構
- 刪掉「In conclusion」「Overall」的總結段
- 拆掉「Despite its... faces challenges... Future Outlook」的僵硬骨架
- 減少 rule of three（不要每次都湊三個）

### 還原節奏（burstiness）
- AI 句子長度均勻。人類會長短交錯——刻意放進短句、片段句、甚至單詞句
- 合併過於工整的並列句；打散「不僅……而且……」

### 收斂用字與標點
- 高密度 AI 詞彙（delve, tapestry, robust, seamless...）擇一保留、其餘換成
  自然說法。**但別當禁用字**——只處理「過度」的部分
- em dash / 粗體 / emoji 依文體節制，不要機械式全刪
- 彎引號換直引號（若目標平台需要）

### 清掉對話與標記殘留
- 刪 Certainly!、I hope this helps、as an AI language model
- 刪 citeturn0search0、oai_citation、utm_source=openai 等殘留
- 補未填的佔位文字 [Name]

## humanization levers（研究導向的槓桿）

harshaneel/humanize 把上述整理成 9 個「humanization levers」，都來自偵測文獻：
自然節奏、真實具體細節、作者聲音、砍套話、語域對齊等。核心洞察是——**同一組讓
文字讀起來像人的編輯，也會移動偵測器的數字**，但那是副產品，不是目標
`[raw/inbox/de-ai/awesome-humanize-tools.md]`。

## 加個性（只在合適時）

去掉 AI 特徵只是一半。成品仍要像「某個人」寫的。在部落格、隨筆、評論、個人
寫作中，保留作者的意見、不確定、複雜情緒、幽默、離題、不均勻的節奏。參考、
技術、法律、事實性文字則保持中性，不硬加第一人稱
`[https://github.com/blader/humanizer/blob/main/SKILL.md]`。

## 天花板：表面改寫改不了什麼

規則式 surface rewrite 能降低 perplexity 類偵測分數（ZeroGPT、QuillBot），但
**過不了學習型分類器**（Grammarly、GPTZero）。要更進一步，需搭配 cross-model
paraphrase、用 base model 重寫、以及人工編輯——詳見 [[wiki/concepts/ai-text-detection.md]]
`[raw/inbox/de-ai/awesome-humanize-tools.md]`。

## 與其他概念的關係

- [[wiki/topics/de-ai-writing.md]] — 上層主題
- [[wiki/concepts/ai-writing-tells.md]] — 要改的對象
- [[wiki/tools/humanize-skills.md]] — 現成的 skill 與工具

## 參考資料

- [blader/humanizer SKILL.md](https://github.com/blader/humanizer/blob/main/SKILL.md)
- [harshaneel/humanize](https://github.com/harshaneel/humanize)
- 素材：[raw/inbox/de-ai/awesome-humanize-tools.md](../../raw/inbox/de-ai/awesome-humanize-tools.md)
