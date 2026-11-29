# Gemini CLI 的 Seedream 扩展 · Ace Data Cloud

生成或编辑 Seedream 图片，并查询原任务。 此扩展由 Ace Data Cloud 独立维护。

[English](../README.md) · [应用和 API Key](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=seedream-gemini) · [当前价格](https://platform.acedata.cloud/models?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=seedream-gemini)

在源码目录运行 `gemini extensions install .`。带版本的发行包发布后，可运行 `gemini extensions install https://github.com/AceDataCloud/SeedreamGemini`。

进入[应用页](https://platform.acedata.cloud/console/applications?utm_source=gemini-cli&utm_medium=referral&utm_campaign=evergreen&utm_content=seedream-gemini)创建或复制 API Key，确认余额并授权所需接口 `/seedream/images`, `/seedream/tasks`。安装时在 **Ace Data Cloud Seedream API Token** 中填写原始 Key，可用 `gemini extensions config seedream-by-ace-data-cloud "Ace Data Cloud Seedream API Token"` 更新。请勿在对话中填写 Key。

先用 `gemini extensions list` 核对安装，再用 `gemini mcp list` 核对连接。在 Gemini CLI 中运行 `/seedream-check` 可读取参考资料。主模型请求可能产生用量。

命令 `/seedream-task ORIGINAL_TASK_ID` 只查询原任务。生成操作可能扣费，请先确认模型、参数与预算。
