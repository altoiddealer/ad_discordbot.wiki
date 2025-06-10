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

### `for_each`

---

## `save` Step

---

## `prompt_user` Step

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