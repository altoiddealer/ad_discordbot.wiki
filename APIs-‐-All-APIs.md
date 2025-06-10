This section of the [dict_api_settings.yaml](https://github.com/altoiddealer/ad_discordbot/settings_templates/dict_api_settings.yaml) configuration defines a list of ALL APIs/endpoints including ones being used for [main functions](./APIs-‐-Bot-API-Functions), and non-main bot functions (via the Tags system / "user commands", etc)

<details>
<summary>Screenshot</summary>

![Screenshot 2025-06-09 164928](https://github.com/user-attachments/assets/73b06a0f-2f81-415d-8002-7f0f12e03ba9)

</details>

## Usage Instructions:

Create a list of APIs by duplicating / editing the examples, and referring to information below.

### Client Parameters

| Parameter  | Value Type  | Description | Default  |
|-----------|----------------|-------------------------------------------|----------|
| name | string | The name to be linked to bot functions / tags / workflow steps | Required |
| enabled | bool | Whether the API should initialize enabled. Can be toggled during runtime via `/toggle_api` | True |
| url | string | The base URL path. Endpoints will complete the routing path | Required |
| default_headers | dict | Can set the default headers for all endpoints. Can be overridden by Endpoints | {Content-Type: application/json} |
| default_timeout | int | Can set the default timeout for all endpoints. Can be overridden by Endpoints | 60 |
| auth | dict | Expected format: `{username: myuser, password: mypass}`. Uses aiohttp.BasicAuth() | None |
| websocket | dict | Configuration for a websocket connection. See [Websocket Configuration](./APIs---Websocket-Config) | None |
| endpoints | list | A list of Endpoint definitions (dictionaries) | [] |

---

### Endpoint Parameters

| Parameter  | Value Type  | Description | Default  |
|-----------|----------------|-------------------------------------------|----------|
| name | string | The name to be linked to bot functions / tags / workflow steps | Required |
| path | string | Completes the url from the client url to the endpoint route | |
| method | string | GET / POST / PUT  **Tip**: If value is `null` (None), calling the Endpoint will simply "return" the payload.  Useful for creating your own API responses locally and feeding preconfigured information into `response_handling` | "GET" |
| headers | dict | Will override `default_headers` if set in Client | {Content-Type: application/json} |
| timeout | int | Will override `default_timeout` if set in Client | 60 |
| retry | int | Number of times to retry on failure | 0 |
| concurrency_limit | int | Limits the number of simultaneous requests being executed by an Endpoint | None |
| response_type | string | Recommended for POST/PUT methods. Valid types: `json` / `text` / `bytes` / `binary` / `image` / `base64` / `base64_json` / `csv` / `yaml` / `html` | "json" |
| payload_type | string | Valid types: `json` / `form` / `multipart` / `query` / `any`. If not specified, bot will try to infer the correct type | "any" |
| payload_base | string / dict | The base payload that may be updated by the bot before submitting to API. Read about the bot's [Payload Injection method](./APIs---Payload-Injection).  Value can be: (1.) Filename for a .json / .yaml / .yml in `/user/payloads/` (2.) A dictionary value (3.) The name of another Endpoint with a "GET" method | None |
| stream | bool | Whether response is streaming. **Not yet implemented** | False |
| response_handling | list | A list of processing steps executed on every response from the endpoint, using [StepExecutor](./StepExecutor). Can be extended via [Workflows](./APIs---Workflows). | [] |

---

