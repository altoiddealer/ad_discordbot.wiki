# Installation

1. **Install oobabooga's [text-generation-webui](https://github.com/oobabooga/text-generation-webui)**

2. **[Create a Discord bot account](https://discordpy.readthedocs.io/en/stable/discord.html), invite it to your server, and note its authentication toke**n.   

4. Move **/ad_discordbot/** and **bot.py** into the directory **/text-generation-webui/**
   ```
     /text-generation-webui/ad_discordbot/(included files)
   
     /text-generation-webui/bot.py
 
5. **Run the .cmd file** in text-generation-webui directory (**ex: cmd_windows.bat**)
   ```
   pip install discord
   ```
   ```
   pip install OpenCV-Python (required for /image command)
   ```

# Running the bot

1. Run the cmd file in text-generation-webui directory (ex: cmd_windows.bat)
   
   python bot.py (args)

   EXAMPLE LAUNCH COMMAND:
   
   python bot.py --loader exllama --model airoboros-l2-13b-gpt4-2.0-GPTQ


   

See included example characters for reference.