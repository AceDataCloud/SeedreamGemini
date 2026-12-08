# Seedream by Ace Data Cloud for Gemini CLI

New installations use `gemini extensions install https://github.com/AceDataCloud/SeedreamMCP`. On an existing installation, run `gemini extensions update seedream-by-ace-data-cloud`, accept the migration release and check for updates again to switch sources. The extension and credential setting names are preserved. For installations pinned to an old tag, install from the new repository URL.

![Seedream](assets/icon.png)

Generate or edit a Seedream image and look up its original task. Ace Data Cloud maintains this independent integration for Gemini CLI.

[简体中文](readme/README_zh_Hans.md) · [API Keys](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=seedream-gemini) · [Current pricing](https://platform.acedata.cloud/models?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=seedream-gemini)

## Install and configure

From the source checkout, run `gemini extensions install .`. After a tagged asset is published, install it with `gemini extensions install https://github.com/AceDataCloud/SeedreamGemini`. The official Gallery discovers eligible public repositories through the `gemini-cli-extension` topic.

Sign in to Ace Data Cloud and create or copy an API Key in [Applications](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=seedream-gemini). Allow the intended service endpoints `/seedream/images`, `/seedream/tasks` and check the available balance. During installation, paste the raw Key into **Ace Data Cloud Seedream API Token**. To update it, run `gemini extensions config seedream-by-ace-data-cloud "Ace Data Cloud Seedream API Token"`.

## Use the extension

Run `gemini extensions list` to confirm installation and `gemini mcp list` to check the connection. In Gemini CLI, `/seedream-check` reads the service reference without generation or search. If your main Gemini model charges per request, starting a prompt may incur model usage.

Use `/seedream-task ORIGINAL_TASK_ID` to retrieve an existing task.

Use generation or editing as requested. Pass reference image URLs as an array when editing and confirm the chosen model and image size against the current tool schema. This extension exposes image generation and editing only.

## Tools and source

`seedream_list_models`, `seedream_list_sizes`, `seedream_generate_image`, `seedream_edit_image`, `seedream_get_task`, `seedream_get_tasks_batch`

The hosted MCP contract lives in [SeedreamMCP](https://github.com/AceDataCloud/SeedreamMCP/tree/cafc75f34ec13d9e71f8ddfb5d0dc28017c7812f). The product illustration comes from the [published product artwork](https://cdn.acedata.cloud/9egrbn.png).
