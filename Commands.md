This bot features many useful **Context Menu Commands** and **Slash Commands**.

**[Managing Permissions](#managing-permissions)   |   [Slash Commands](#slash-commands)   |   [Context Menu Commands](#context-menu-commands)**

<img width="495" alt="commands" src="https://github.com/user-attachments/assets/cd40ff7f-dc24-4e57-acd6-2f39f3f07302">

(Screenshot uploaded on 8/9/2024)

---

## Managing Permissions

Permissions for the bot's Commands can be modified for each server it is in via **`Server Settings > Integrations`**.

See here for more about [Command Permissions](https://support.discord.com/hc/en-us/articles/4644915651095-Command-Permissions).

The only permissions that the bot manages are for Direct Messages. By default, almost all commands are disabled for Direct Messages.  The few which are allowed can be enabled/disabled via [config.yaml](https://github.com/altoiddealer/ad_discordbot/blob/main/settings_templates/config.yaml)

<img width="762" alt="Screenshot 2024-08-09 212014" src="https://github.com/user-attachments/assets/bbc129f9-9a8f-47b0-aefa-6e451f7185e0">

---

## Slash Commands

These are invoked by typing "/" followed by the command.

|  Command  |  description  |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| **/announce** | Toggles a channel to receive / stop receiving announcements from the bot (model changes, character change, etc) |
| **/character** | Change character! |
| **/helpmenu** | Presents this list of commands. |
| **/image** | Advanced image generation command, includes prompt, negative prompt, whether to use the LLM (generate from its reply), Img2Img, Inpaint Mask, and extension options as configured (ControlNet, Face Swap) |
| **/imgmodel** | Change Stable Diffusion model & payload settings as defined in **[dict_imgmodels.yaml](https://github.com/altoiddealer/ad_discordbot/blob/main/settings_templates/dict_imgmodels.yaml)** |
| **/llmmodel** | Change TextGen WebUI model. Your local TextGen WebUI settings will be applied, if defined (see [Saving UI Defaults](https://github.com/oobabooga/text-generation-webui/wiki/06-%E2%80%90-Session-Tab) )  |
| **/main** | Set main channel for bot so it can reply without being called by name |
| **/prompt** | Extra options for prompting the LLM. |
| **/reset_conversation** | Reloads the current character and clears the chat history |
| **/restart_sd_client** | If your SD WebUI API encounters an error, this command can often resolve it by signaling it to restart. |
| **/save_conversation** | Saves the current chat history to `/text-generation-webui/logs/` |
| **/set_server_settings_channel** | Assign a channel as the "Settings Channel" for the "Post Active Settings" feature |
| **/set_server_voice_channel** | The bot can speak on a Voice Channel in each server with [TTS extension support](https://github.com/altoiddealer/ad_discordbot/wiki/tts-output) |
| **/speak** | Make the bot speak whatever text you want, using available voices and languages for the TTS extension in use |
| **/statistics_llm_gen** | Send various general statistics which are logged for novelty |
| **/sync** | Can be used to update command menus with the most recent information available. Rarely necessary. |
| **/toggle_auto_change_imgmodels** | This can turn on / turn off a feature which will automatically change Image Models |
| **/toggle_tts** | Can be used to **disable TTS** or **re-enable TTS**. This cannot directly **enable TTS**, the bot must first be launched with a TTS client specified in **[config.yaml](https://github.com/altoiddealer/ad_discordbot/blob/main/settings_templates/config.yaml)** |

<img width="950" alt="Screenshot 2024-03-25 210801" src="https://github.com/altoiddealer/ad_discordbot/assets/1613484/ad3f02fd-a5c6-4b45-a94b-9a385e3d7baa">

(/image command)

---

## Context Menu Commands (AKA App Commands)

Right-click on a message from yourself or the bot, then hover over `Apps` and select a context menu command.

These commands can be used on **any** message that exists in the bot's current internal history - basically, any recent messages.

Unlike **text-generation-webui**, these commands can target any message in history, not just the most recent generation.

|  Command  |  description  |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| **edit history** | Allows you to modify any message in chat history to your liking. The bot is able to edit its own **discord message**. |
| **continue** | Tries generating more tokens for the response. Very effective when paired with **edit history**. |
| **regenerate replace** | Works like "Regenerate" in text-generation-webui. Regenerates the reply and replaces the old one. |
| **regenerate create** | A more advanced version that creates a new response without deleting the old one. Instead, it automatically toggles the previous reply as "Hidden". The responses from this command are managed very methodically, give it a shot! |
| **toggle as hidden** | Hides or reveals a message exchange in the chat history. It's like deleting it, except you have the option to bring it back. |

<img width="285" alt="355901004-8964bf42-e7b5-43b1-aed5-5ebafcc79ee2" src="https://github.com/user-attachments/assets/77f71a0d-7434-4098-ab8c-832cb2575469">

