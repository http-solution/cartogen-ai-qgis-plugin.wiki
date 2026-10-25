> This page is generated from the repository on every merge to `main`; changes made here are overwritten.

### `create_plan` _(task-management)_

Create a multi-step execution plan for complex spatial tasks.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes |  |
| `task_descriptions` | array[string] | yes |  |

### `set_task_preview` _(task-management)_

Set a task to PREVIEW_READY state before applying destructive spatial edits.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `task_id` | string | yes |  |
| `code_snippet` | string | yes |  |
| `rationale` | string | no |  |
| `is_destructive` | boolean | no |  |

### `store_global_memory` _(task-management)_

Store persistent global preference/note across sessions.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `key` | string | yes |  |
| `value` | string | yes |  |

### `store_project_memory` _(task-management)_

Store persistent key-value note for current project. Only when the user asked you to remember something; never store coordinates or data values.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `key` | string | yes |  |
| `value` | string | yes |  |

### `update_task` _(task-management)_

Update status of a task in current plan (TODO, IN_PROGRESS, PREVIEW_READY, CONFIRMED, DONE, FAILED).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `task_id` | string | yes |  |
| `status` | string | yes |  |
| `result` | string | no |  |
| `rationale` | string | no |  |
| `code_snippet` | string | no |  |
