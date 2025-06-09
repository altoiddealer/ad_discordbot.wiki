This section of the [dict_api_settings.yaml](https://github.com/altoiddealer/ad_discordbot/settings_templates/dict_api_settings.yaml) configuration defines a list of ALL APIs/endpoints including ones being used for [main functions](./APIs-‐-Bot-API-Functions), and non-main bot functions (via the Tags system / "user commands", etc)

<details>
<summary>Screenshot</summary>

![Screenshot 2025-06-09 164928](https://github.com/user-attachments/assets/73b06a0f-2f81-415d-8002-7f0f12e03ba9)

</details>

## Usage Instructions:

Create a list of APIs by duplicating / editing the examples.

### Parameters

| Parameter  | Value Type  | Description | Default  |
|-----------|----------------|-------------------------------------------|----------|
| name | string | The name to be linked to bot functions / tags / workflow steps | |
| enabled | bool | Whether the API should initialize enabled. Can be toggled during runtime via `/toggle_api` | True |
| url | string | The base URL path. Endpoints will complete the routing path | |
| default_headers | dict | Can set the default headers for all endpoints. Can be overridden by Endpoints | {} |
| default_timeout | dict | Can set the default timeout for all endpoints. Can be overridden by Endpoints | {} |
| auth | 
self.auth = auth
self.endpoints: dict[str, Endpoint] = {}.name = name
self.session:Optional[aiohttp.ClientSession] = None
self.enabled = enabled
self.url = url.rstrip("/")
self.default_headers = default_headers or {}
self.default_timeout = default_timeout
self.auth = auth
self.endpoints: dict[str, Endpoint] = {}