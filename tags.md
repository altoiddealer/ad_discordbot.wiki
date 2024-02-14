# Tags

The 'tags' feature is a versatile method to tailor the bot's behavior for your use case.

Tags may be defined in **dict_tags.yaml** for global effect, as well as in character cards and imgmodel definitions.

**Notes:**
- 'trigger' key is recommended for most tags (except 'global_tag_keys' and 'tag_preset_name').
- Multiple comma-separated trigger phrases can be used per each tag (trigger: 'a boy,a dog' can match either 'a boy' or 'a dog')
- You may simplify triggers using this syntax: 'a {boy|dog}' --- the script will read this as 'a boy,a dog'
- The behavior of tags listed higher may override ones listed lower. Sources are also prioritized: character > imgmodel > base_tags > global_base_tags
- Valid tag keys are detailed at the end of this file and on GitHub

## Relevant to all tags:

| tag name       | value type        | description                                               | default  |
|----------------|----------------------|-----------------------------------------------------------|----------|
| search_mode    | string              | Search method for trigger matching. 'user' = user prompt only / 'llm' = bot reply only / 'userllm' = search both for matches | userllm |
| trigger        | string | Recommended for most tags (except 'global_tag_keys' and 'tag_preset_name'). | None |
| case_sensitive | True/False         | If the triggers are case sensitive                        | False |
| on_prefix_only | True/False         | If triggers must be matched at beginning of the searched text | False |


## Relevant to text generation (LLM):

| tag name           | value type        | description                                                                                        | default  |
|--------------------|----------------------|----------------------------------------------------------------------------------------------------|----------|
| time_message       | string with a {)     | datetime is inserted at {}. Bot will not be told the current date/time unless a tag is active with 'time_message' or 'time_offset' | None |
| time_offset        | integer/float                  | 0 = today's date (system time). -0.5 shifts the current date to be 12 hours ago. (UOM = days)   | 0.0 |
| instruct           | string with a {}   | Useful for adding text before and/or after your prompt to the LLM.                                  | None |
| insert_text        | ''                   | Text you may want to insert relative to the matched search text.                                    | None |
| insert_text_method | string              | Relevant in tags with key 'pinsert_text'. 'after' = insert value after matched text / 'before' = before text / 'replace' = replace text | after |
| text_joining       | ' '                  | Relevant to all insertion methods except "replace"                                                  | ' ' |
| swap_character     | string             | Filename of character in /characters (do not include extension). That character's name, context, and state parameters will be used in LLM payload. | None |
| load_history       | integer                    | 0 = default (all history included) / -1 = prompt excludes chat history / > 1 = llm only sees this many recent exchanges. | 0 |
| save_history       | True/False        | Whether to save this interaction to history or not.                                                 | True |

## Relevant to img generation (A1111):

| tag name                | value type | description                                                                                                    | default  |
|-------------------------|---------------|----------------------------------------------------------------------------------------------------------------|----------|
| image_response         | True/False  | If LLM's reply should include A1111 img generation                                                            | False |
| img_censoring          | integer             | 0 = disabled / 1 = blur image / 2 = block image from being generated                                           | 0 |
| face_swap          | string             | Filename for a face image to be used with Reactor extension. Valid file types: .png, .jpg, .txt (containing base64 string). Extension may be included or omitted from the value.                                           | None |
| positive_prompt        | string      | Text you may want to insert relative to the matched text in the image prompt.                                  | None |
| positive_prompt_method | string         | Relevant to 'positive_prompt'. 'after' = insert value after matched text / 'before' = before text / 'replace' = replace text | after |
| positive_prompt_prefix | string      | Insert text at the beginning of the image positive prompt                                                     | None |
| positive_prompt_suffix | string      | Insert text at the end of the image positive prompt                                                             | None |
| negative_prompt_prefix | string      | Insert text at the beginning of the image negative prompt                                                     | None |
| negative_prompt        | string      | Insert text at the end of the image negative prompt ('_suffix' also works)                                     | None |
| img_text_joining       | string          | Relevant to all insertion methods except "replace"                                                              | ', ' |
| payload                 | {dictionary}  | Replacements for A1111 payload. Must be formatted as a dictionary.                                             | None |
| img_param_variances    | {dictionary}  | Randomization ranges for A1111 payload parameters. Must be formatted as a dictionary.                          | None |
