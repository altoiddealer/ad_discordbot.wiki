## Installation

1. **Install oobabooga's [text-generation-webui](https://github.com/oobabooga/text-generation-webui)**

2. **[Create a Discord bot account](https://discordpy.readthedocs.io/en/stable/discord.html), invite it to your server, and note its authentication token**.

3. Clone this repository into **/text-generation-webui/**
   ```
   git clone https://github.com/altoiddealer/ad_discordbot
   ```

4. Move **bot.py** out of **/ad_discordbot/** -> into **/text-generation-webui/**

   `/text-generation-webui/bot.py`

   `/text-generation-webui/ad_discordbot/(remaining files)`

5. **Run the .cmd file** in text-generation-webui directory (**ex: cmd_windows.bat**), and performing the following commands:
   ```
   pip install -r ad_discordbot\requirements.txt
   ```

6. **Enter your bot token (from Step 2) into the CMD window**

   <img width="559" alt="Screenshot 2024-05-25 100216" src="https://github.com/altoiddealer/ad_discordbot/assets/1613484/ff5207ec-954e-4e71-975d-ce171c1c42c8">

8. **The bot should now be up and running!**
  
   If a Welcome message does not appear in your main channel, you can use `/helpmenu` to see it.

   A number of user settings files will appear (copied in from **`/user_settings/`**) where you can customize the bot.

   `config.yaml` , `dict_base_settings.yaml` , `dict_cmdoptions.yaml` , `dict_imgmodels.yaml` , `dict_tags.yaml`

---

### Running the bot

1. **Run the .cmd file** in text-generation-webui directory (**ex: cmd_windows.bat**)
   ```
   python bot.py (args)
   ```

   **EXAMPLE LAUNCH COMMAND:**
   ```
   python bot.py --loader exllama --model airoboros-l2-13b-gpt4-2.0-GPTQ
   ```
2. Use [command](https://github.com/altoiddealer/ad_discordbot/wiki/commands) **/character** to choose a character.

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

1. **Run the .cmd file** in text-generation-webui directory (**ex: cmd_windows.bat**), and performing the following commands:

   Required for bot to join a discord voice channel:
   ```
   pip install pynacl
   ```

2. **Install your TTS extension**.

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

5. Ensure that your bot has sufficient permissions to use the Voice channel and/or upload files (From your bot invite/Discord Developer portal, and your Discord server/channel settings)

6. Configure **config.yaml** in the section **discord** > **tts_settings**

7. If necessary, model file(s) should download on first launch of the bot.  If not, then first launch textgen-webui normally and enable the extension.

8. **Your characters can have their own settings including voices!  See example character M1nty for usage**

---

## Updating

1. **Open a cmd window** in **/ad_discordbot/** and **git pull**
   ```
   git pull
   ```

2. **IF bot.py has changed:**

   Copy and Replace **bot.py** -> into the directory **/text-generation-webui/** (*overwriting old version*)

   `.../text-generation-webui/bot.py`

   /text-generation-webui/ad_discordbot/(remaining files)

3. **IF other files have changed ('config.yaml', 'dict_X.yaml', etc:**

   **The bot should continue functioning, but you may miss out on new features until migrating new settings to your existing settings**
   - migrate the changes from the files in **`settings_templates`** into your settings,
   - **OR** migrate values from your settings into a copy of the updated templates

   **Example**: config.yaml gets updated with a new feature.

   Solution is to either:

   * Update your existing config.yaml with the new feature,

   * **OR** make a copy of the new config.yaml and update it with your settings.
