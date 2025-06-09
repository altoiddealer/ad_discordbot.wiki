This section of the [dict_api_settings.yaml](https://github.com/altoiddealer/ad_discordbot/settings_templates/dict_api_settings.yaml) configuration establishes which API the bot will use for each "main function", including unknown APIs so long as instructions are followed carefully.

<details>
<summary>Screenshot</summary>

![Screenshot 2025-06-09 163320](https://github.com/user-attachments/assets/f7191722-0a91-4c0f-bd3c-d568c598e963)

</details>

## Usage Instructions:

### Required:
- Define new APIs in main section "all_apis", then link them by name (**case sensitive!!**)

- Ensure each "endpoint_name" matches

### Known APIs:

The remainder of this config section can otherwise be largely ignored for known APIs, as the expected handling is executed on the backend.

**ImGen**: Automatic1111 / Forge / ReForge / ComfyUI

**TextGen**: (not applicable yet)

**TTSGen**: Alltalk

---

### For unknown APIs:
- Comment out or set null value for any data in this section which is N/A for the API (ex: Commenting/removing 'post_options' will disable posting imgmodel change params)
- You may need to research the input/output structure for your API endpoints to configure "_key" values. ('response_handling' can also be used to return expected value types - more on this below)
- The extra "_key" values in this section (ei: 'output_file_path_key') are intended to simplify common expected API behavior, but **ARE NOT REQUIRED**.
    Example scenario: Your main TTS client's 'post_generate' endpoint returns raw data (bytes). The bot's main functions need the file path. ...What should I do?
                    - Set 'output_file_path_key: null' (or remove the line)
                    - Define a "response_handling" for this endpoint (in 'all_apis') so it returns a file path after the last 'step'