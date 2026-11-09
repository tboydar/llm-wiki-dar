# 素材：Wikipedia「Signs of AI Writing」摘錄

- 來源：Wikipedia:Signs of AI writing（WikiProject AI Cleanup 維護）
  鏡像：https://github.com/softaworks/agent-toolkit/blob/main/skills/writing-clearly-and-concisely/signs-of-ai-writing.md
- 原文：https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- 蒐集日期：2026-05（研究用途）
- 性質：描述性（descriptive）觀察清單，不是規則，也不是「禁用字」清單。

> 重要前提：這些特徵只是「可能是 AI 生成」的訊號，不是問題本身。人類寫作
> 也會出現這些特徵（LLM 本來就是學人類文本）。機械式套用會把真人的聲音也
> 一起抹掉。em dash 的例子：Mark Twain 每千字用 10.13 個、GPT-4.1 用 10.62
> 個、Meta Llama 用 0 個。

## 一、Regression to the Mean（回歸平均）

LLM 用統計方式猜下一個字，傾向產出「對最多情況都適用」的最可能結果，因此
會把具體、罕見、細膩的事實，換成通用、正面、聽起來重要的描述。原本「第一個
火車連結器的發明人」會變成「產業界的革命性巨擘」——同時變得更不具體又更誇大。

衍生特徵：
- **過度強調象徵、遺產、重要性**：stands/serves as, is a testament/reminder,
  plays a vital/pivotal role, underscores its importance, reflects broader,
  symbolizing its enduring impact, key turning point, indelible mark,
  deeply rooted, profound heritage, steadfast dedication
- **過度強調知名度、報導、媒體曝光**：independent coverage, national media
  outlets, active social media presence（列一堆媒體名證明主體很重要）
- **膚淺分析**：用現在分詞（-ing）結尾片語硬掛意義——ensuring, highlighting,
  emphasizing, reflecting, underscoring, showcasing, aligns with, contributing
  to。特別明顯的是主詞是「事實/事件」而非「人」時（事實不會 highlight 東西）
- **推銷式語言**：continues to captivate, groundbreaking, stunning natural
  beauty, enduring legacy, nestled, in the heart of, boasts a
- **說教式免責聲明**：it's important to note/remember, may vary
- **總結與結論**：In summary, In conclusion, Overall（長輸出愛加「Conclusion」段）
- **挑戰與未來展望的公式化段落**：Despite its ... faces several challenges ...,
  Future Outlook, Challenges and Legacy

## 二、Language and Grammar（語言與文法）

- **過度使用 AI 詞彙**：align with, crucial, delve（2025 前）, emphasizing,
  enduring, enhance, fostering, garnered, highlight, interplay, intricate,
  key（形容詞）, landscape, leveraging, multifaceted, notably, nuanced, realm,
  robust, seamless, shed light on, showcasing, streamline, tapestry,
  testament, underpin, underscore, vibrant, vital。這些字常一起出現。
- **否定平行結構**：Not only ... but ...；It is not just about ..., it's ...
- **否定列舉**：no ..., no ..., just ...；What matters is ..., not ..., not ...
- **三的法則（rule of three）**：形容詞、形容詞、形容詞；短語、短語、和短語
- **模糊歸因意見**：Industry reports, Observers have cited, Some critics argue
- **過度同義詞變化 / elegant variation**：因 repetition penalty，同一角色反覆換詞
  （protagonist, key player, eponymous character）
- **假範圍（false ranges）**：from ... to ... 但兩端根本不在同一尺度上
- **標題用 Title Case**：段落標題把每個主要字都大寫

## 三、Punctuation and Formatting（標點與格式）

- **過度粗體**：機械式把每個關鍵詞都加粗，像「key takeaways」
- **inline-header 垂直清單**：清單項目後接粗體小標 + 冒號 + 描述
- **emoji**：在標題或項目符號前放 emoji
- **過度 em dash（—）**：用在人類會用逗號、括號、冒號的地方，且方式公式化
- **彎引號與彎撇號**："..." '...' 取代直引號；混用時更可疑
- **主旨行（Subject:）**：貼進來的文字帶 email 主旨行

## 四、Communication Intended for the User（本該給使用者看的對話）

- **協作式用語**：I hope this helps, Of course!, Certainly!, You're absolutely
  right!, Would you like..., is there anything else, let me know, here is a
- **知識截止免責**：as of my last knowledge update, While specific details are
  limited/scarce, not widely documented, based on available information
- **prompt 拒絕**：as an AI language model, I'm sorry
- **phrasal template / 佔位文字**：[Entertainer's Name]、access-date=2025-XX-XX

## 五、Markup（標記語言）

- LLM 不熟 wikitext，慣用 Markdown（## 標題、* 粗體、--- 分隔線）
- ChatGPT 特有殘留：citeturn0search0, :contentReference[oaicite:0]{index=0},
  oai_citation, ({"attribution":{"attributableIndex":"X-Y"}})
- URL 帶 utm_source=openai 或 utm_source=chatgpt.com

## 六、Citations（引用）

- 虛構 / 幻覺參考文獻；壞掉的外部連結（404）；無效 DOI / ISBN checksum
- 有 reference 但正文沒用到

## 七、人類寫作的訊號 / 無效指標

- 2022-11-30（ChatGPT 公開）之前的文字幾乎不可能是 AI 生成
- 能解釋自己的編輯選擇 → 偏向人類
- **無效指標**（別拿來當證據）：完美文法、「呆板/機械」的文風、
  「花俏/學術」的用字、書信體、連接詞、奇怪的 wikitext

## 八、偵測工具的警告

- 不要只靠 GPTZero 之類的 AI 偵測工具；它們錯誤率不低、對改寫/空格改動脆弱
- 重度使用 LLM 的人判斷正確率約 90%（意味每標 10 篇就可能誤告 1 人）
- 不常用 LLM 的人只比隨機猜好一點
