Character files can include a variety of additional parameters to avoid having to fiddle with settings and options when changing from one character to the next.

* These options are updated / take effect when the bot is loaded, and when using **/character** command

* Including these options will overwrite current / default settings

* Omitting options for **behaviors** and **state** will not cause settings to disappear or break, **so feel free to omit anything that you feel you would never change from default.**

---

**[Using Voice Channel](#using-voice-channel)   |   [Behavior](#behavior)   |   [State](#state)   |   [Extensions](#extensions)  |  [Tags](#tags)**

---

<img width="622" alt="optional-character-settings" src="https://github.com/altoiddealer/ad_discordbot/assets/1613484/62cc929d-b232-493b-b29e-5440ac7fe3aa">

## Custom Character Properties

| Optional Parameter  | value type    | description  | default  |
|------------|---------------|--------------|--------------|
| **use_voice_channel** | True/False | Whether the character can join VC | False |
| **behavior** | {dict} | Definitions for general behaviors of the bot | See below |
| **state** | {dict} | Definitions for [text-generation-webui parameters](https://github.com/oobabooga/text-generation-webui/blob/main/docs/Generation-Parameters.md) | See base_settings.yaml |
| **extensions** | {dict} | Not just limited to TTS - **any** extensions defined here will be toggled by the character | None |
| **[Tags](./tags)** | {dict} | Robust and versatile system to customize the character's behavior | see dict_tags.yaml |

---

## Using Voice Channel

See [Installation](https://github.com/altoiddealer/ad_discordbot/wiki/installation#getting-tts-responses-from-the-bot-tested-alltalk_tts-coqui_tts-silero_tts-elevenlabs_tts) for requirements.

Just add `use_voice_channel: True`, along with the TTS extension info, to any character you want to speak their responses.

---

## Behavior

You don't have to worry about this feature so much unless you see something you want to customize.

| Parameter                       | Default Value | Description                                                    |
|---------------------------------|---------------|----------------------------------------------------------------|
| ignore_history                  | False         | If True, never retain chat history                             |
| reply_with_image                | 0.0           | 0.0 = never happens / 1.0 = always happens                    |
| reply_to_itself                 | 0.0           | 0.0 = never happens / 1.0 = always happens                    |
| chance_to_reply_to_other_bots   | 0.0           | Chance for bot to reply when other bots speak in main channel |
| reply_to_bots_when_adressed     | 0.0           | Chance for bot to reply when other bots mention it by name    |
| only_speak_when_spoken_to       | true          | This value gets ignored if you're talking in the bot's main channel |
| ignore_parentheses              | true          | Bot ignores you if you write like this                         |
| go_wild_in_channel              | true          | Whether or not the bot will always reply in the main channel  |
| conversation_recency            | 600           | How long (in seconds) a user is determined to be "in active conversation" |

---

## State

There's really too many parameters to list here. Refer to [dict_base_settings.yaml](https://github.com/altoiddealer/ad_discordbot/blob/main/dict_base_settings.yaml) as well as [text-generation-webui](https://github.com/oobabooga/text-generation-webui)

<img width="870" alt="Screenshot 2024-03-26 205347" src="https://github.com/altoiddealer/ad_discordbot/assets/1613484/8eaa133c-156d-4bad-9b3d-e8d46223d525">


---

## Extensions

Character specific extension params will be applied on startup and character change.
These will override any default extension settings defined natively (in '/text-generation-webui/settings.yaml')
Must be defined using exact name of extension (in '../extensions/'). ** Check the extension's 'script.py' for valid params. **

Example formatting:
```
extensions:
  alltalk_tts:
    activate: True            # controls if alltalk_tts runs or not.
    voice: female_01.wav      # name of a file in text-generation-webui/extensions/alltalk_tts/voices/  (Should be 6-8sec .wav file)
    language: English         # valid options: Arabic, Chinese, Czech, Dutch, English, French, German, Hungarian, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish, Turkish
    narrator_enabled: false
    narrator_voice: female_01.wav
    local_temperature: 0.7
    local_repetition_penalty: 10.0
    remove_trailing_dots: false
    show_text: false
  coqui_tts:
    activate: false
    voice: female_01.wav
    language: English
```

---

## Tags

Characters can have their own defined 'Tags'

Refer to the [Tags Wiki Page](./tags)

<img width="861" alt="Screenshot 2024-03-26 205316" src="https://github.com/altoiddealer/ad_discordbot/assets/1613484/9e0f6349-88ae-47f1-a51b-e4adf9a51c9f">
