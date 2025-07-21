Great! You installed the bot... now what?

---

## First Run

- You will be prompted to enter your "Bot Token" - you must enter this! This is mentioned in [Installation](https://github.com/altoiddealer/ad_discordbot/wiki/Installation).
- All Settings files will automatically be copied into the `/user/settings/` directory on first run.  You are welcome to manually copy those settings files if you want to get a head start on customization.
- You may see an outdated greeting message listing a few of the bot's features!

---

## Characters

Applicable even if you are not using Text Generation WebUI!  These go in **`/user/characters/`** (and/or TGWUI's **`/user_data/characters/`**)

Change characters via **`/character`** command.

Character files give "character-specific" control for the following:
- Affect the bot's name and avatar
- Can include  **[Tags definitions](https://github.com/altoiddealer/ad_discordbot/wiki/tags)**
- Can override settings for **[Behaviors](https://github.com/altoiddealer/ad_discordbot/wiki/behaviors)**
- Can override settings for Text Generation WebUI parameters, and even TGWUI Extensions!
- Can toggle the visibility of the character in **`/character`** menu command (ei: the character can be just a "swap character" - see **[Tags](https://github.com/altoiddealer/ad_discordbot/wiki/tags#text-generation-tags)**
- Can make the bot join voice channels on startup (can also be done manually via **right-click bot name in Discord**: **`Apps -> Bot Join VC`**)

---

## Example Characters, Payloads, etc

In the **`/examples`** directory are a number of helpful examples.

**You should consider copying most/all of these to your user directory**

- **Characters**
  - **M1nty** - Includes example usage for all character-specific features
  - **Prompt_Enhancer_15** / **..XL** - Examples of "swap characters" that can be triggered via **[Tags](https://github.com/altoiddealer/ad_discordbot/wiki/tags#text-generation-tags)** for image prompt enhancement.
  - **Imgmodel_Selector** - an example to demonstrate the usage of the **`flow` Tag** ("flow" creates a multi-pass event, such as prompting the LLM with one character, then using the result in the next pass)
- **Comfy Workflows**

  Some example payloads if using **[ComfyUI](https://github.com/comfyanonymous/ComfyUI)** which can be loaded/executed via **[Custom Commands](https://github.com/altoiddealer/ad_discordbot/wiki/custom-commands)** as well as **[API Calls and Workflows](https://github.com/altoiddealer/ad_discordbot/wiki/APIs#using-tags-for-api-calls-and-workflows)**. I suggest organizing these separately from "payloads".
- **Payloads**
  - You will need to add payloads to your **`/user/payloads/`** for use with **[APIs](https://github.com/altoiddealer/ad_discordbot/wiki/APIs)**.
  - These are intended to be used in your **[API Endpoint configurations](https://github.com/altoiddealer/ad_discordbot/wiki/APIs-%E2%80%90-All-APIs#endpoint-parameters)** - **You may want to tweak some values but, otherwise, most of this is drop-in ready!**
- **Wildcards**

  You can add **`.txt`** files to your **`user/wildcards/`** dir to be used with the **[Dynamic Prompting](https://github.com/altoiddealer/ad_discordbot/wiki/dynamic-prompting)** feature
- **Images**

  Just some examples of the sort of additional content you can add to your user directory, as input for various bot features.

---

## Settings Management

**It is strongly recommended to install [Visual Studio Code](https://code.visualstudio.com/)** as this is very good text editor for adjusting the Bot settings (Sorry no fancy Gradio interface!)

You do not have to worry about Updates ruining/discarding your settings - the `/user/` directory is ignored by git.

If new main settings are added to `config.yaml`, you will see a message on script init to alert you of the missing settings, which you can then migrate from `/settings_templates` whenever you get tired of seeing the cmd warning.

---

### Nifty Shortcuts in VS Code

- **Adjust indentation levels for multiple lines**:

  - Select the lines
  - Press **`Ctrl + [`** (decrease) or **`Ctrl + ]`** (increase)

- **Toggle `# comments` for multiple lines**:

  A quick and easy way to disable/enable data!

  - Select the lines
  - Press **`Ctrl + /`**

---

### Value Types in Settings (YAML)

**Ensure you understand these basic value types**:
- **strings** (text)
- **integers/floats** (numbers)
- **lists** (collection of values)
- **dictionaries** (collection of key-value pairs)

**Expand the window below for a quick rundown!**

<details>
  <summary>Explanation of Each Value Type</summary>

- **String:**

  A piece of text. Write it as-is, or put it in quotes if it has special characters or spaces.

  Example:

  `name: Alice`

  ---

- **Integer / Float:**

  A number. Integers have no decimals, floats do.

  Example:

  ```
  age: 30      # integer  
  weight: 65.5 # float
  ```

  ---

- **List:**

  A collection of values. Lists can be written in two ways:

  - Hyphen style (block format) – each value starts with a **`-`**

    ```
    fruits:
      - apple
      - banana
      - orange
    ```

  - Brackets (inline format) – all items in one line

    `fruits: [apple, banana, orange]`

  ---

- **Dictionary**:

  A collection of key-value pairs (think of a mini list of labels and their values).

  Example:

  ```
  person:
    name: Bob
    age: 40
  ```

</details>

---

### Indentation Matters

YAML uses indentation (spaces) to show what belongs to what. Think of it like outlining ideas. Items that are "inside" something else are indented under it.  Try out the **[hotkeys in VS Code](https://github.com/altoiddealer/ad_discordbot/wiki/Getting-Started/_edit#nifty-shortcuts-in-vs-code)**, making this a breeze!

---

### Settings Hierarchy

- **[dict_base_settings.yaml](https://github.com/altoiddealer/ad_discordbot/blob/main/settings_templates/dict_base_settings.yaml)** mirror the bot's internal defaults - customize these for your base-level settings.

- Character-specific settings (in character files), **[ImgModel Settings](https://github.com/altoiddealer/ad_discordbot/blob/main/settings_templates/dict_imgmodels.yaml)**, and any overrides from **[Tags](https://github.com/altoiddealer/ad_discordbot/wiki/tags)** will have higher priority.

---

## Discord Settings

Not to be confused with internal bot settings - there are many options at your fingertips on the Discord side.

Take some time to explore Permissions in your server that are associated with the bot.
- Adjust which channels the bot may join
- Limit commands to certain roles/etc

---

## Text Generation WebUI

**Applicable if you installed the bot with TGWUI Integration**

- Model-specific settings are handled in same fashion as in the Web UI (are read from `/text-generation-webui/user_data/models/config-user.yaml`).

  It's recommended to load each model with your desired settings (in the Web UI) and click "Save Settings".

  <details>
    <summary>Screenshot</summary

  ![tgwui-models](https://github.com/user-attachments/assets/05b9d1d7-aa1e-4b5d-9f78-32e0ef74d952)

  </details>

- **Any TGWUI command line flags can be used in the bot's [CMD_FLAGS.txt](https://github.com/altoiddealer/ad_discordbot/blob/main/CMD_FLAGS.txt)**

  - Startup with a specific model (do not need to include model param flags if you saved model params via the WebUI as described above)

  - Launching TGWUI extensions (most should be compatible, but not all!)

- The bot acknowledges all TGWUI user data (characters, presets, grammar, instruction templates, etc).

- The bot has it's own internal history management system. By default, the bot will export chat histories to the TGWUI `/user_data/logs`. This can be disabled in **[config.yaml](https://github.com/altoiddealer/ad_discordbot/blob/main/settings_templates/config.yaml#L69)**

- You can change LLM models (or unload!) at any time via **`/llmmodel`** command.

---

## Image Generation

This bot is designed to use virtually **any** API-enabled image generation software.

There is additional convenience and features for **"Known"** ImgGen APIs: **[ComfyUI](https://github.com/comfyanonymous/ComfyUI), [SD Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge), [SD ReForge](https://github.com/Panchovix/stable-diffusion-webui-reForge), [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI), and [Automatic1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui/)**

1. Enable **`imggen`** in **[config.yaml](https://github.com/altoiddealer/ad_discordbot/blob/main/settings_templates/config.yaml#L90-L91)**
2. Ensure that you have **payloads** for **txt2img / img2img** in your **`/user/payloads`** directory - [recommended to just copy them from Examples as described here](https://github.com/altoiddealer/ad_discordbot/wiki/getting-started#example-characters-payloads-etc).
3. In your **`api_settings.yaml`** config file, **ensure that**:
  - Your Imggen API is named in the **`main_bot_functions`** section
  - Your Imggen API(s) are "enabled"
  - The **`payload_base`** (the payload file) is correctly linked in the `**txt2img / img2img**` endpoints.
4. If you are **NOT** using one of the "Known APIs", you'll need to **[Carefully follow the instructions from this section down](https://github.com/altoiddealer/ad_discordbot/wiki/APIs-%E2%80%90-Bot-API-Functions#for-unknown-apis)**

---

### LoRA Syntax Among Imggen APIs

The bot has sophisticated methods in place to correctly apply LoRAs for **ALL** known APIs (mentioned above) when used in prompts / injected via Tags system.

**Expected format**: `<lora:Name-Of-The-Lora:1.0>`

**YOU DO NOT NEED TO INCLUDE SUBDIRECTORY IN THE LORA NAME**

(Example: YOU **DO NOT** NEED `SDXL` HERE: `<lora:SDXL/My-XL-Lora:1.0>`)

---

### Sampler Names / Schedulers

The bot has sophisticated methods in place to correct **MOST** invalid sampler names / schedulers - if you are switching between APIs.

---

### A111 / Forge / ReForge

These APIs have the best build-in support for ControlNet, ReActor (face swapping), as well as some other extension support.

---

### ComfyUI

The bot uses a sophisticated [Payload Injection System](https://github.com/altoiddealer/ad_discordbot/wiki/APIs-%E2%80%90-Payload-Injection) for complicated payloads such as the ones used by ComfyUI.

**To make management even easier**, there are [Utility scripts](https://github.com/altoiddealer/ad_discordbot/tree/main/utils/inject_bot_vars_to_payload) 
- **`inject_placeholders.bat`** - Adds a default "overrides" to your workflow, and attempts to plug in **`"{{variable_syntax}}"`** wherever keys are matched (you will likely still have to go in and link a few values manually)
- **`resolve_placeholders.bat`** - Use this to essentially revert the changes of the utility above (injects the override values, then deletes the overrides dictionary)

The **[Custom Commands](https://github.com/altoiddealer/ad_discordbot/wiki/custom-commands)** feature was designed with ComfyUI in mind! This is an amazing way to execute any workflows - quickly and easily create as many as you wish! Very flexible and powerful!!

---

### SwarmUI

I'm not personally very experienced with using SwamUI, but I went through great lengths to ensure compatibility.

SwarmUI users will be pleased to see how everything works!