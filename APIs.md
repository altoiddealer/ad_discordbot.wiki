## Overview

This system allows any API-compatible software to be executed via the [Tags System](./tags) and User Commands (upcoming feature).

**APIs can also be configured to hook into the bot's core features**:

- Image Generation

- Text Generation (coming soon)

- TTS Generation

Previously limited to specific software integrations, this new approach opens the gates for any compatible API system through a flexible, YAML-based configuration.  A separate configuration for "Workflows" allows extending Endpoint default behaviors (for example, running specific ComfyUI workflows with unique handling for each one).

---

## Key Features:

- Plug-in any HTTP/WebSocket API

- Flexible multi-step response handling and workflows

- Integrated with [Tags System](./tags)

- Reusable presets to reduce config duplication

- Generalized logic supporting progress tracking, base64 decoding, file saving, and more

---

## Configuration

**Click on any configuration topic for more information**

### [Bot API Functions](./APIs-‐-Bot-API-Functions)

**Defines APIs/endpoints for the bot's "main functions" (bot commands, message responses, etc). Only one "main client" allowed for each: ImgGen / TextGen / TTSGen**

### [All APIs](./APIs-‐-All-APIs)

**A list of ALL APIs/endpoints including ones being used for main functions, and non-main bot functions (via the Tags system / "user commands", etc)**

You may define any number of APIs and Endpoints here (a list of dictionaries), making them available to use for various bot functions,
  including the "main" apis above, the Tags system (dict_tags.yaml), planned "user commands" feature (not yet implemented), etc.

'payload_type' is recommended for all POST/PUT methods. Valid types: json (default) / form / multipart (file) / query

### Presets

Any dictionary value in `dict_api_settings.yaml` can be updated via **Presets** to limit redundancy.

Simply define the preset in the `presets` section, then link it by name wherever you want it injected.

When used (for example in an Endpoint) any key values explicitly defined there will override values from the preset.

<details>
<summary>Screenshot</summary>

<img width="770" alt="Screenshot 2025-06-09 213940" src="https://github.com/user-attachments/assets/11a7428a-6400-43f0-b9ea-60b9ffaf1b36" />

</details>

### [Workflows](./APIs---Workflows)

**For executing custom logic beyond default Endpoint behaviors (ei: add additional post-processing from a 'post_txt2img' endpoint call). For non-main functions only (N/A to main functions)**

---

## Response Handling

## Using Tags and Workflows

- Triggering APIs via Tags
- Workflow Syntax and Logic

## Examples

- Example: Image Generation
- Example: Translation Workflow

## Advanced Topics

- Preset Injection

- Error Handling

- File Saving and Decoding

## FAQ & Troubleshooting

## Changelog