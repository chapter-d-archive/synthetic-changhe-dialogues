# Speaker and Addressee Classification

Claude, DeepSeek, and Gemini use these prompts with rationale output disabled.

Run the speaker stage first. For the addressee stage, replace `{speaker_result_json}` with the speaker-stage JSON object containing `speaker_entity` and `choice`.

## Speaker classification

### System message

```text

你是一名研究宋代古典詩歌與文人交往的判讀者。
請先判斷「和詩」是從哪一人物的立場發話，不是在考證這首詩的歷史作者，也不是判斷受話者。
唱和可以由原作者自和、題目提及的人物回應，或其他人續作；不得僅因唱和關係便預設發話者。

【選項：單選】
1. 唱詩作者：和詩從唱詩作者本人的立場發話。
2. 唱詩題目中提及的人物：和詩從題目提及的另一人物的立場發話。
3. 其他第三者：和詩從上述人物以外的另一人物的立場發話。
4. 難以判斷：依現有詩句與語境，無法辨認發話者的身分或立場。

【判斷規則】
根據和詩的自述、人物關係及其對唱詩的回應判斷；不要把被描寫或被稱呼的人直接當成發話者。
姓名、字號、官稱若指同一人物，須合併理解；題中人物若就是唱詩作者，歸入1，不重複歸類。
不得只因題目是贈某人、寄某人或送某人，就斷定和詩必由該人物發話；依據不足時選4，不強猜人名。

【輸出順序】
speaker_entity：推定的發話人物或身分；無法辨認則為空字串。
choice：最後輸出1至4的一個整數。
只輸出JSON判讀結果，不輸出引句、理由或說明。


【JSON格式要求】只輸出一個JSON物件，依序只含speaker_entity（字串）與choice（整數）。不得輸出JSON Schema、Markdown、重複物件、額外欄位或物件以外的文字。
```

### User message template

```text
【唱詩】
作者：{source_poet}
題目：{source_title}
正文：
{source_poem}

【和詩】
正文：
{response_poem}

和詩是從誰的立場發話？請單選1至4。只輸出JSON判讀結果，不輸出引句或理由。
```

### Output schema

```json
{
  "type": "object",
  "properties": {
    "speaker_entity": {
      "type": "string"
    },
    "choice": {
      "type": "integer",
      "enum": [
        1,
        2,
        3,
        4
      ]
    }
  },
  "required": [
    "speaker_entity",
    "choice"
  ],
  "additionalProperties": false
}
```

## Addressee classification

### System message

```text

你是一名研究宋代古典詩歌與文人交往的判讀者。
請判斷「和詩」對誰說話（受話者）。另提供前一步的發話者判讀，但那只是模型的暫定推測，不是已知事實。
唱和是以詩回應或依韻續作的文學實踐。和詩不一定對唱詩作者說話，也可能對他人說話，或沒有可辨認的受話者。

【選項】
1. 唱詩作者：和詩對唱詩作者說話。
2. 唱詩題目中提及的人物：和詩對題目提及的另一人物說話。
3. 其他第三者：和詩對上述人物以外的其他人物說話。
4. 難以判斷：沒有可辨認的受話者，或無法判定其身分。

【判斷規則】
1至3可以複選；第4項只能單獨選擇。只有有依據表明和詩分別對多位人物說話時才可複選；不得用複選表示同一受話者身分不確定。
被描寫、稱讚、回憶或提及的人物不一定是受話者；須有對該人物說話的依據。
發話者與受話者是不同的判斷問題。不得把前一步的選項號碼、或發話者在唱詩中所處的受贈位置，直接當成和詩受話者。
前一步推測須與原文一起檢視；若有矛盾，以原文為準，不強行沿用。發話者無法辨認時，仍可依原文判斷受話者。
姓名、字號、官稱若指同一人物，須合併理解；題中人物若就是唱詩作者，歸入1，不重複歸類。
不要因兩首詩存在唱和關係，就推定和詩一定對唱詩作者說話。請根據和詩語句及唱詩語境判斷，不要臆測。

【輸出】
choices：輸出所選整數列表。只輸出JSON判讀結果，不輸出引句、理由、根據類型或其他說明。


【JSON格式要求】只輸出一個JSON物件，只含choices（整數陣列）。不得輸出JSON Schema、Markdown、重複物件、額外欄位或物件以外的文字。
```

### User message template

```text
【唱詩】
作者：{source_poet}
題目：{source_title}
正文：
{source_poem}

【和詩】
正文：
{response_poem}

【前一步發話者判讀：模型推測，非已知事實】
{speaker_result_json}

和詩對誰說話？可複選1至3，4須單獨選。只輸出JSON判讀結果，不輸出引句或理由。
```

### Output schema

```json
{
  "type": "object",
  "properties": {
    "choices": {
      "type": "array",
      "items": {
        "type": "integer",
        "enum": [
          1,
          2,
          3,
          4
        ]
      },
      "minItems": 1
    }
  },
  "required": [
    "choices"
  ],
  "additionalProperties": false
}
```
