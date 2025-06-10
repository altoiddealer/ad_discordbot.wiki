# Introduction

**StepExecutor** is the processing system used by both **API Endpoint `response_handling`** and **Workflows**

- Streamlines many complicated functions via simple "Step" configurations:
   - Processes each defined "Step" sequentially
   - Can execute a "for-each" loop of steps from a list of data
   - Can even run a step "groups" in parallel
- Uses a sophisticated context management system
  - Step results / extracted values can be stored via `save_as`
  - Context values, Bot Variables, even Websocket variables can be used anywhere in the system **which will automatically resolve to their actual values**

---

# Steps

## Iterative Steps

### `group`

Executes multiple step sequences in parallel, each defined as a list of steps.

Each item in the config is a list of steps (a sub-workflow), which is executed in parallel with others.

**Config**: sub-lists of Steps sequences (any **Steps**)

**Returns**: A `list` of results from each parallel sub-sequence

---

### `for_each`

Runs a sub-**StepExecutor** for each item in a list or each key-value pair in a dict.

| Options | Option Description |
|--------|---------|
| in | The list object to be iterated over (A variable saved to context) |
| as | A label to use for dynamic placeholders, based on the current index |
| steps | `list` of **Steps** to be executed. Each value from the **in** list is the input data for each loop |

<details>
<summary>Example Usage</summary>

```
    response_handling:
      # Capture 'images' list as context variable "image_list"
      - extract_key: images
        save_as: image_list
      # Execute a 'for loop' of steps on each value in 'image_list'
      - for_each:
          in: image_list
          as: image
          steps:
            - decode_base64: true          
            - save:
                file_format: png
                file_path: "images"
                file_name: "img_{image_index}"
```

</details>

---

## `save`

Saves input data to a file

| Parameter  | Value Type  | Description | Default  |
|--------|---------|---------|---------|
| file_format | string | (optional) Explicit format (e.g. 'json', 'jpg'). When not provided, script will try to infer the correct type | |
| file_name | string | (optional) File name to save as (without extension) | |
| file_path | string | (optional) Should be a path relative to `/output`. Can be a full path (path must be configured as "allowed" in **`config.yaml`**) | |
| use_timestamp | bool | Whether to add a timestamp to the filename | True |

**Returns** dictionary

```
{"path": str(full_path),
"format": file_format,
"name": file_name,
"data": the_original_input_data}
```

---

## `prompt_user`

Prompts the user for input via Discord message interaction. Files (image, video, autio, etc) are read as a `io.BytesIO` object.

| Parameter  | Value Type  | Description | Default  |
|--------|---------|---------|---------|
| prompt | string | The message the bot will send to the user | "Please respond." |
| type | string | Valid values: `text`, `file` | |
| timeout | int | How long it should wait to receive the input before cancelling | 60 |

**Returns** dictionary

```
{"file": file_obj, "filename": filename}
```

---

## Data Manipulation Steps

### `pass`

### `extract_key`

### `extract_values`

### `return`

### `type`

### `cast`

### `map`

### `regex`

---

## API Related Steps

### `call_api`

### `track_progress`

### `poll_api`

---

## Other Steps

### `decode_base64`