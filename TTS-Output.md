## Getting TTS responses from the bot

**Tested: [alltalk_tts](https://github.com/erew123/alltalk_tts), coqui_tts, silero_tts, [edge_tts](https://github.com/Unorthodox-oddball/text-generation-webui-edge-tts), and elevenlabs_tts**

---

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

6. Configure **config.py** in the section **discord** > **tts_settings**

7. If necessary, model file(s) should download on first launch of the bot.  If not, then first launch textgen-webui normally and enable the extension.

8. **Your characters can have their own settings including voices!  See example character M1nty for usage**
