# 素材：AI 過度使用字詞的量化研究

- 蒐集日期：2026-05（研究用途）
- 性質：多個研究與新聞報導的數據摘錄，用來把「AI 味」從主觀印象拉回量化證據。

## Pew Research：ChatGPT 後網路用字尖峰

- 來源：Pew Research Center — Key words and punctuation favored by AI has
  spiked since the release of ChatGPT
  https://www.pewresearch.org/chart/key-words-and-punctuation-favored-by-ai-has-spiked-since-the-release-of-chatgpt/
- AI-typical vocabulary（樣本限 2022-11-30 之後發佈的頁面）：
  additionally, align with, boasts, bolstered, crucial, delve, emphasizing,
  enduring, enhance, essential, fostering, garner, highlight, interplay,
  intricate, key, landscape, meticulous, perfectly, pivotal, showcase,
  significant, tapestry, testament, underscore, valuable, vibrant
- em dash 從 2024 起陡升；chatbot 偏好字從 2023 起在網路上變多。

## Kobak et al. 2025（Science Advances）

- Delving into LLM-assisted writing in biomedical publications through
  excess vocabulary
  https://www.science.org/doi/10.1126/sciadv.adt3813
- 用「超額字頻」（excess word frequency）量化 LLM 對生醫論文用字的影響，
  類比 COVID 詞彙分析法。

## Juzek & Ward 2025（COLING）

- Why Does ChatGPT "Delve" So Much? Exploring the Sources of Lexical
  Overrepresentation in Large Language Models
  https://arxiv.org/abs/2412.11385
- 探討 RLHF 等對齊過程如何造成特定字（如 delve）被過度代表。

## humanizeai.com 的字頻分析（部落格，帶研究引用）

- 來源：Common AI Words and Phrases
  https://humanizeai.com/blog/common-ai-words-phrases/
- 重點：在 407 個「AI 風格字」中，只有 23 個的超額頻率達 5 倍以上。
  "delves" 是最極端的異常值——2024 學術寫作出現頻率是 ChatGPT 前趨勢預測值的
  28.2 倍。多數 AI 字沒那麼誇張。啟示：別把所有清單上的字當禁用字。

## Washington Post 2025 分析

- What are the clues that ChatGPT wrote something? We analyzed its style
  https://www.washingtonpost.com/technology/interactive/2025/how-detect-chatgpt-em-dash/
- 分析 em dash、否定平行、emoji 等風格特徵的實際分佈。

## 常見「ChatGPT 詞彙指紋」（walterwrites.ai / grammarly 彙整）

- delve, pivotal, robust, leverage, tapestry, realm, showcase, underscore,
  seamless, foster, navigate, testament, landscape
- 常見片語：delve into, at its core, it's important to note, in today's
  fast-paced world, when it comes to, a testament to, plays a crucial role

## 中文語境的「AI 味」（cnblogs 等中文來源，多為工具行銷文）

- 中文 AI 味特徵（社群觀察，非嚴謹研究）：
  - 句式工整對仗、節奏均勻、缺乏長短句變化
  - 愛用「不僅……而且……」「不是……而是……」「值得注意的是」
  - 條列 + 總分總結構、每段都要下小結
  - 過度使用「賦能、抓手、閉環、生態、維度、底層邏輯」等詞
  - 情感平淡、缺乏具體個人經驗與細節
- 這些多來自去 AI 味工具的行銷內容，宣稱可「降 AI」「過檢測」，可信度需保留，
  當作社群語感的 data point，不是權威來源。
