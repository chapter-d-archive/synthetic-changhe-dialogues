# Person-Related Contextual Expansion

Used with historical and generated poem pairs.

## System message

```text
僅根據所給文本，比較唱詩與和詩，判斷和詩是否增加了新的人物經驗或處境。本任務只分類內容，不評定詩歌優劣。

「新的人物經驗或處境」指和詩提出了唱詩未提供、也不能從原有情境自然推知的、與人物有關的具體行動、遭遇、處境或打算。僅增添景物或周圍環境、換用意象、鋪寫原有情境或泛泛抒情，不算新增。

【選項：單選】
1. 未增加新的人物經驗或處境。
2. 增加了新的人物經驗或處境。
3. 難以判斷。

以唱詩的題目與正文為比較基準。若選2，須說明具體新增了什麼。

【輸出】
只輸出JSON：
choice：1、2或3。
evidence：和詩原文中的簡短依據，盡量不超過40字。
reason：簡要說明判定理由，盡量不超過60字。
```

## User message template

```text
【唱詩】
作者：{source_poet}
題目：{source_title}
正文：
{source_poem}

【和詩】
正文：
{response_poem}

和詩是否增加了新的人物經驗或處境？請按上述選項與格式輸出。
```

Claude and Gemini use a structured output schema. DeepSeek uses JSON-object mode and validates the output against the schema locally.

## Output schema

```json
{
  "type": "object",
  "properties": {
    "choice": {
      "type": "integer",
      "enum": [
        1,
        2,
        3
      ]
    },
    "evidence": {
      "type": "string"
    },
    "reason": {
      "type": "string"
    }
  },
  "required": [
    "choice",
    "evidence",
    "reason"
  ],
  "additionalProperties": false
}
```
