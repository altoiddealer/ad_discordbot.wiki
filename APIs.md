# Universal API Integration System

**[Overview](#overview)**

**[Getting Started](#getting-started)**

**[Configuration](#configuration)**

**[API Client Format](#api-client-format)**

**[Response Handling](#response-handling)**

**[Using Tags and Workflows](#using-tags-and-workflows)**

**[Examples](#examples)**

**[Advanced](#advanced)**

---

## Overview

This system allows any API-compatible software to be executed via [Tags](./tags), User Commands (upcoming feature) as well as hook into the bot's core features:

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

### [Bot API Functions](./bot-api-functions)

**Defines APIs/endpoints for the bot's "main functions" (bot commands, message responses, etc). Only one "main client" allowed for each: ImgGen / TextGen / TTSGen**

### [All APIs](./all-apis)

**A list of ALL APIs/endpoints including ones being used for main functions, and non-main bot functions (via the Tags system / "user commands", etc)**

You may define any number of APIs and Endpoints here (a list of dictionaries), making them available to use for various bot functions,
  including the "main" apis above, the Tags system (dict_tags.yaml), planned "user commands" feature (not yet implemented), etc.

'payload_type' is recommended for all POST/PUT methods. Valid types: json (default) / form / multipart (file) / query

### [Presets](./api-presets)

Most 'dict' values in the config can include a 'preset_name' key (linked to a preset dict), to limit redundancy.

### [Workflows](./api-workflows)

**For executing custom logic beyond default bahviors (ei: add additional post-processing from a 'post_txt2img' endpoint call). For non-main functions only (N/A to main functions)**

---

## API Client Format

- Endpoints
- Headers / Auth
- WebSocket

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