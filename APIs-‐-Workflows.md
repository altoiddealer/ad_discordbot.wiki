Workflows are for executing custom logic beyond default Endpoint behaviors (ei: add additional post-processing from a 'post_txt2img' endpoint call).

Works similarly to `response_handling`, using [StepExecutor](https://github.com/altoiddealer/ad_discordbot/wiki/StepExecutor)

Workflows are not applicable for "Main functions".

<img width="1138" alt="Screenshot 2025-06-09 214424" src="https://github.com/user-attachments/assets/63d3c247-97be-4bc0-9ffe-85dfc49f91a9" />

---

### `run_workflow` Tag

The primary usage is via the [Tags](./Tags) system, via the `run_workflow` tag.

Any string values can contain formatting syntax (for Bot Variables, or key values in current Context dict), ex: `"{prompt}"` will be replaced with the actual user's text.

**Arguments**:

| Parameter  | Value Type  | Description | Default  |
|-----------|----------------|-------------------------------------------|----------|
| name | string | The name of the workflow | |
| queue_to | string | (optional) The name of the task queue the bot should process this in. Valid options: `history_queue`, `gen_queue`, `normal_queue` |  `gen_queue` |
| input_data | Any | (optional) The initial data to start with | `{}` |
| context | dict | (optional) The initial context to start with | `{}` |


**Screenshot from `dict_tags.yaml`**

<img width="560" alt="Screenshot 2025-06-09 214807" src="https://github.com/user-attachments/assets/30eabb2f-141c-4e70-ae35-c3a9e8b56b33" />


**Screenshot from `dict_api_settings.yaml`**

<img width="635" alt="Screenshot 2025-06-09 214857" src="https://github.com/user-attachments/assets/8f52a601-ea3e-4860-9008-64bc58cb7014" />


