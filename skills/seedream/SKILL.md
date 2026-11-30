---
name: seedream
description: "Generate or edit a Seedream image and look up its original task."
---

# Seedream by Ace Data Cloud

Use `seedream_list_models` to inspect reference data. Use generation or editing as requested. Pass reference image URLs as an array when editing and confirm the chosen model and image size against the current tool schema. This extension exposes image generation and editing only.

Before a request that spends service credits, use the user's existing authorization and review current price. Use the native sensitive setting `Ace Data Cloud Seedream API Token` for API Keys and keep credentials out of prompts and logs.

After submitting an authorized generation, retain the original task ID and use `seedream_get_task` with `task_id` to retrieve it. Report pending, successful, or failed states as returned. A timeout does not establish a failed submission. Report actual media URLs when the terminal result supplies them. A second generation is a separate action.
