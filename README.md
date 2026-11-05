# Generating Synthetic Dialogues for Classical Chinese Poetry

Prompt templates for extracting inputs, generating changhe (唱和) response poems, and evaluating their dialogic characteristics. The Chinese messages preserve the wording and order of the corresponding notebook templates. Values in braces represent per-example inputs.

## Input extraction

- [Respondent candidate extraction](prompts/extraction/respondent_candidates.md)
- [Experience proposition extraction](prompts/extraction/experience_propositions.md)

## Response poem generation

The same four input templates serve three stages. The teacher uses them to generate synthetic training responses. SFT uses them as input messages paired with the validated teacher response. At test time, Prompting uses the Qwen3-32B base model. Each SFT condition uses Qwen3-32B with its corresponding LoRA adapter.

| Prompt | Specified respondent | Candidate experience propositions | Held-out generation conditions |
| --- | --- | --- | --- |
| [Vanilla](prompts/generation/vanilla.md) | No | No | Vanilla Prompting, Vanilla SFT |
| [Respondent-only](prompts/generation/respondent_only.md) | Yes | No | Resp.-only SFT |
| [Experience-only](prompts/generation/experience_only.md) | No | Yes | Exp.-only SFT |
| [Full](prompts/generation/full.md) | Yes | Yes | Full Prompting, Full SFT |

### Message construction

- **Teacher generation.** Send the system message and the two user content blocks in order. The generation files show both blocks in one template and identify the heading that starts the second block. The blank line at that boundary is the separator used to join the blocks for SFT and test inference. If a returned teacher response fails validation, use the [repair template](prompts/generation/teacher_repair.md). If no usable response is available or the request fails, retry with the original prompt.
- **SFT training.** Use the original system message and joined user message as input. Store the validated teacher response, including a repaired response that passes validation, as the assistant target.
- **Test inference.** Send the system message and joined user message. Apply the Qwen3 chat template with `add_generation_prompt=True` and `enable_thinking=False`.

The following shows the SFT message layout for one record. The system and user placeholders here stand for the complete messages from the corresponding generation file.

```json
{
  "messages": [
    {"role": "system", "content": "{system_message}"},
    {"role": "user", "content": "{user_message}"},
    {"role": "assistant", "content": "【和詩正文】\n{response_poem}\n\n【詩題】\n{response_title}"}
  ]
}
```

Fill in the poem's line count and characters per line. Render `{rhyme_requirements}` as one item per fixed rhyme character, for example `第2句末必須用「山」；第4句末必須用「還」`. Join multiple items with `；` and use `無可辨識的固定次韻字` when no fixed rhyme character can be identified. For `{unknown_rhyme_positions}`, join the affected line numbers with `、` and use `無` when the list is empty.

## LLM judge prompts

- [Speaker and addressee classification](prompts/judges/speaker_addressee.md). Claude, DeepSeek, and Gemini use this shared prompt with rationale output disabled.
- [Person-related contextual expansion](prompts/judges/person_context_expansion.md) for historical and generated poem pairs.
