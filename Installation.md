## Installation

1. **Install oobabooga's [text-generation-webui](https://github.com/oobabooga/text-generation-webui)**

2. **[Create a Discord bot account](https://discordpy.readthedocs.io/en/stable/discord.html), invite it to your server, and note its authentication token**.

   !!! **IMPORTANT: You must allow your bot to have "Privileged Intents" for "`MESSAGE_CONTENT`"** !!!
   
   !!! **[Enabling Privileged Intents](https://discord.com/developers/docs/topics/gateway#enabling-privileged-intents)** !!!

4. Clone this repository into **/text-generation-webui/**
   ```
   git clone https://github.com/altoiddealer/ad_discordbot
   ```

5. **Run the updater** for your OS (**ex: update_windows.bat**) which will install requirements:

6. **Run the launcher** for your OS (**ex: start_windows.bat**)

7. **Enter your bot token (from Step 2) into the CMD window**

   <img width="559" alt="Screenshot 2024-05-25 100216" src="https://github.com/altoiddealer/ad_discordbot/assets/1613484/ff5207ec-954e-4e71-975d-ce171c1c42c8">

8. **The bot should now be up and running!**
  
   If a Welcome message does not appear in your main channel, you can use `/helpmenu` to see it.

   A number of user settings files will appear (copied in from **`/user_settings/`**) where you can customize the bot.

   `config.yaml` , `dict_base_settings.yaml` , `dict_cmdoptions.yaml` , `dict_imgmodels.yaml` , `dict_tags.yaml`

---

### Running the bot

1. **Run the launcher** for your OS (**ex: start_windows.bat**)

  - **Optionally** add launch flags to **CMD_FLAGS.txt**

   **EXAMPLE CMD Flags:**
   ```
    --loader exllama --model airoboros-l2-13b-gpt4-2.0-GPTQ
   ```

2. In Discord UI, use [command](https://github.com/altoiddealer/ad_discordbot/wiki/commands) **/character** to choose a character.

---

## Usage:

### Getting responses from the bot:

* @ mention the bot

* Use [command](https://github.com/altoiddealer/ad_discordbot/wiki/commands) **/main** to set a main channel. **The bot won't need to be @ mentioned in main channels.**

* If you enclose your text in parenthesis (like this), the bot will not respond.

### Getting image responses from the bot

(**A1111 or sd-webui-forge must be running!**)

* By default, starting your request with "draw " or "generate " will trigger an image response via the Tags system (see **`dict_tags.yaml`**)

* Use **/image** command to use your own prompt with advanced options

### Getting TTS responses from the bot (Tested: alltalk_tts, coqui_tts, silero_tts, elevenlabs_tts)

1. **Install your TTS extension**.

   **Follow the specific instructions for your TTS extension!!**

   Example instructions for **coqui_tts**:

   **Run the .cmd file** in text-generation-webui directory (**ex: cmd_windows.bat**), and performing the following commands:

   Linux / Mac:
   ```
   pip install -r extensions/coqui_tts/requirements.txt
   ```

   Windows:
   ```
   pip install -r extensions\coqui_tts\requirements.txt
   ```

2. Ensure that your bot has sufficient permissions to access the Voice channel and/or upload files (From your bot invite/Discord Developer portal, and your Discord server/channel settings)

3. Configure **config.yaml** in the section **discord** > **tts_settings**

4. If necessary, model file(s) should download on first launch of the bot.  If not, then first launch textgen-webui normally and enable the extension.

5. **Your characters can have their own settings including voices!  See example character M1nty for usage**

---

## Updating

1. **Run the launcher** for your OS (**ex: start_windows.bat**)

2. **IF settings template files have changed ('config.yaml', 'dict_X.yaml', etc:**

   **The bot should continue functioning, but you may miss out on new features until migrating new settings to your existing settings**
   - migrate the changes from the files in **`settings_templates`** into your settings,
   - **OR** migrate values from your settings into a copy of the updated templates

   **Example**: config.yaml gets updated with a new feature.

   Solution is to either:

   * Update your existing config.yaml with the new feature,

   * **OR** make a copy of the new config.yaml and update it with your settings.
