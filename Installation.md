## Installation

1. **Install oobabooga's [text-generation-webui](https://github.com/oobabooga/text-generation-webui)**

2. **[Create a Discord bot account](https://discordpy.readthedocs.io/en/stable/discord.html), invite it to your server, and note its authentication token**.

3. Clone this repository to a safe location. (**NOT into /text-generation-webui/**)
   ```
   git clone https://github.com/altoiddealer/ad_discordbot
   ```
3. **Make a copy** of the cloned repository, into **/text-generation-webui/**

   `.../text-generation-webui/ad_discordbot/`
  
4. Move **bot.py** out of subdirectory **/ad_discordbot/** -> into the directory **/text-generation-webui/**

   `/text-generation-webui/bot.py`
   
   `/text-generation-webui/ad_discordbot/(remaining files)`

5. **Add the bot token (from Step 2) into **/ad_discordbot/config.yaml**
   
6. **Run the .cmd file** in text-generation-webui directory (**ex: cmd_windows.bat**), and performing the following commands:
   ```
   pip install -r ad_discordbot\requirements.txt
   ```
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

1. **Open a cmd window** in the **/ad_discordbot/** cloned repository (See step 3 in Installation) and **git pull**
   ```
   git pull
   ```

2. **IF bot.py has changed:**
  
   Copy and Replace **bot.py** -> into the directory **/text-generation-webui/** (*overwriting old version*)

   `.../text-generation-webui/bot.py`
   
   /text-generation-webui/ad_discordbot/(remaining files)

3. **IF other files have changed ('config.yaml', 'dict_X.yaml', etc:**
  
   **You will need to compare changes, and either:**
   - migrate the changes into your active setup, OR
   - migrate values from your active setup into the fresh new files

   **Example**: config.yaml gets updated with a new feature.
   
   Solution is to either:

   * Update your existing config.yaml with the new feature, OR
     
   * Make a copy of the new config.yaml and update it with your settings.