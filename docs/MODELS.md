# 接入其他模型（OpenAI 兼容）— 使用与原理指南

> 适用版本：v3.5.0+。DeepSeek House 不局限于 DeepSeek：任何提供 **OpenAI 兼容接口** 的服务商、自建网关或本地推理服务（Ollama 等）都可以接入。

## 1. 原理：什么是 OpenAI 兼容协议

DeepSeek House 的每次对话都是一次标准 OpenAI Chat Completions 请求：

```
POST {Base URL}/chat/completions
Authorization: Bearer <API Key>
Content-Type: application/json

{
  "model": "<模型 ID>",
  "messages": [{ "role": "system", "content": "..." }, { "role": "user", "content": "..." }],
  "temperature": 1.0,
  "max_tokens": 4096,
  "stream": true,
  "tools": [ /* 可选：函数调用工具 */ ]
}
```

- 响应为 SSE 流（`data: {...}` 行），逐段返回 `content`、`reasoning_content`/`reasoning`、`tool_calls`。
- **应用只发送标准字段**：`model`、`messages`、`temperature`、`max_tokens`、`stream`、`tools`、`tool_choice`、`response_format`、`top_p`、`stop`、`seed` 等；不会发送 DeepSeek 专有参数。推理内容是**响应**里的可选字段，服务商不支持时自然为空。
- 模型列表来自 `GET {Base URL}/models`（`Authorization: Bearer <API Key>`）；拉取失败或服务未实现该端点时，可直接手动输入模型 ID。
- 图片消息使用标准多模态 content 数组：`[{type:'text',text},{type:'image_url',image_url:{url:'data:image/...'}}]`。
- 工具调用使用标准 `tools` / `tool_calls` / `role:'tool'` 结构，由模型自行决定是否调用。

因此：**只要服务商（或其代理）兼容 `/chat/completions` 与 `Bearer` 鉴权，就能在本应用里使用**，模型可以是 GPT、Claude、Gemini（经代理）、Qwen、GLM、Kimi、Llama 等。

## 2. 服务商预设（9 个）

应用内 `App.getModelProviders()` 与「API 密钥」页的服务商下拉提供以下预设（`{id,name,baseUrl,exampleModel,note,keyRequired}`）：

| # | id | 名称 | Base URL | 模型示例 | Key |
| --- | --- | --- | --- | --- | --- |
| 1 | deepseek | DeepSeek | `https://api.deepseek.com` | `deepseek-chat`（可 `deepseek-reasoner`） | 必填 |
| 2 | openai | OpenAI | `https://api.openai.com/v1` | `gpt-4o-mini` | 必填 |
| 3 | openrouter | OpenRouter | `https://openrouter.ai/api/v1` | `openai/gpt-4o-mini` | 必填 |
| 4 | siliconflow | 硅基流动 | `https://api.siliconflow.cn/v1` | `deepseek-ai/DeepSeek-V3` | 必填 |
| 5 | kimi | Kimi（月之暗面） | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` | 必填 |
| 6 | zhipu | 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` | `glm-4-flash` | 必填 |
| 7 | qwen | 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` | 必填 |
| 8 | groq | Groq | `https://api.groq.com/openai/v1` | `llama-3.3-70b-versatile` | 必填 |
| 9 | ollama | 本地 Ollama | `http://127.0.0.1:11434/v1` | `llama3.2` | 可留空 |

> 说明：各服务商模型目录变化较快，表中为示例；请以「从 API 获取」拉取到的 `/models` 或服务商官方文档为准。
> OpenRouter 的模型名常带斜杠/冒号（如 `anthropic/claude-3.5-sonnet:beta`）；本应用模型名最长 **160 字符**。

## 3. 操作步骤

1. 打开 **设置 → API 密钥 → 添加密钥**。
2. 在「服务商」下拉选择预设（自动填入 Base URL 与示例模型，可修改），或直接填写任意 OpenAI 兼容 Base URL。
3. 填入 API Key（本地/内网 Ollama 可留空）与模型（可留空，稍后拉取）。
4. 保存后点 **测试连接**（显示可用模型数或错误原因）；也可在密钥页设为默认。
5. 或在 **模型选择器 → 从 API 获取**：应用按当前会话所使用密钥的 Base URL 请求 `/models`，结果写回该密钥对应的模型缓存/目录；然后选择模型。
6. 选中模型后写入 `chat.model` 与 `prefs.model`；模型选择器可随时切换；模型 ID 支持手动输入（斜杠/冒号/版本后缀）。
7. **每会话独立**：聊天顶栏「本会话设置」里可以选独立的 API 密钥与人设；不同会话可同时用不同服务商/模型。
8. 应用内 **接入其他模型指南**：可从模型选择器/密钥页打开，查看同一份说明（由 `App.getModelGuide()` 提供结构化数据）。

## 4. 本地 Ollama（免 Key / 内网）

- 安装并启动 Ollama：`ollama serve`；拉模型：`ollama pull llama3.2`。
- Base URL 填 `http://127.0.0.1:11434/v1`（同设备）或 `http://<内网IP>:11434/v1`（局域网）。
- API Key **可以留空**（应用不发送 Authorization；也可填任意占位 token 如 `ollama`，Ollama 不校验）。
- 模型名填 `ollama list` 中的名称（如 `llama3.2`、`qwen2.5:7b`）。点「从 API 获取」可拉取本地模型列表。
- 允许的本地/内网主机：`127.0.0.1`、`localhost`、`0.0.0.0`、`[::1]`、`10.x.x.x`、`192.168.x.x`、`172.16-31.x.x`、`*.local`，以及常见 Docker 主机名 `host.docker.internal`。
- 注意：手机上的「127.0.0.1」指手机自己；要访问电脑上 Ollama，请用电脑局域网 IP，并确保电脑防火墙允许 11434 端口。
- 本地服务使用明文 http；公网服务请使用 https，避免 API Key 明文传输。

## 5. 支持能力与限制

| 能力 | 说明 |
| --- | --- |
| 流式输出 | 标准 SSE；若服务商不支持流式，可在设置中关闭流式。 |
| 系统提示词/温度/max_tokens | 标准字段；不同模型对温度范围、最大 tokens 有差异，超限可能返回 400。 |
| 推理/思考内容 | 识别响应中的 `reasoning_content` 与 `reasoning` 并折叠展示；不向服务端发送 DeepSeek 专有字段。 |
| 工具调用 | 通过标准 `tools`/`tool_calls`；需模型支持 function calling，否则模型不会调用插件/原生工具（或服务商报 400）。 |
| 图片/视觉 | `image_url` 多模态数组；需所选模型支持视觉，纯文本模型可能忽略或报错。 |
| `/models` | 用于「从 API 获取」；部分兼容服务不实现该端点，此时请手动输入模型 ID。 |
| 每会话选择 | `chat.keyId`（独立 Key）+ 内联人设 `chat.persona`（独立 prompt/模型/温度）。 |
| 机器人与自动回复 | 机器人可绑定 `keyId`/`personaId`，自动回复使用绑定的 Key 与人设 prompt。 |

**不支持的协议**：

- **Anthropic 原生 API**（`/v1/messages`、`x-api-key` 头）与 **Gemini 原生 API**（`generateContent`）不兼容。
- 解决方式：使用 **OpenRouter**（同一 Key 可调 Claude/Gemini 等，模型名如 `anthropic/claude-3.5-sonnet`、`google/gemini-2.0-flash`），或自建 **LiteLLM / one-api / New API** 等 OpenAI 兼容代理后填入代理 Base URL。

## 6. 错误排查

### 401 Unauthorized / 鉴权失败

- Key 错误、过期或被禁用；Key 与服务商/Base URL 不匹配（例如把 OpenAI Key 填到 DeepSeek 地址）。
- 处理：重新粘贴该服务商的 Key；本地 Ollama 可留空 Key；使用「测试连接」验证；检查 Key 是否开启了模型权限。

### 404 Not Found / 地址不存在

- Base URL 路径不对：常见是缺少 `/v1`（OpenAI/Groq/OpenRouter/硅基流动/Kimi）、缺少 `/v4`（智谱）或 `/compatible-mode/v1`（通义）。
- 或该服务商不提供 `/chat/completions`、`/models`。
- 处理：对照上表修正 Base URL；不要把 `/chat/completions` 写进 Base URL（应用会自动拼接）。

### model_not_found / 模型不存在

- 模型 ID 拼写错误；账号无权访问；模型名未按服务商格式（OpenRouter 需 `vendor/model`，Ollama 需本地已 pull 的名称）。
- 处理：使用「从 API 获取」从 `/models` 选择，或核对服务商文档；注意大小写、斜杠、冒号与版本后缀（如 `:beta`、`:free`）。

### 400 Bad Request / 参数错误

- 温度超出该模型范围、`max_tokens` 过大，或模型不支持 `tools`/图片。
- 处理：调整温度/最大 tokens；换支持工具/视觉的模型，或关闭图片/工具后重试。

### 其他

- **无法连接本地服务**：确认 Ollama 已启动、端口正确、设备同网段；不要用 `localhost` 访问另一台设备。
- **模型列表为空**：服务商未实现 `/models` 或权限不足；手动输入模型 ID 即可。
- **工具不生效**：部分模型不支持 function calling，或服务商忽略 `tools`；换用支持工具调用的模型。
- **上下文超限**：不同模型上下文窗口不同；应用按字符预算压缩历史，仍报超限时请减小上下文或换更大窗口模型。

## 7. 安全与隐私

- API Key 仅保存在本机（原生 SharedPreferences）；`localStorage` 与导出的备份文件**不包含** API Key/Base URL 明文。
- 请求由设备直接发往你填写的 Base URL；请只使用可信服务商/代理，公网务必使用 https。
- 日志不会打印 API Key；错误提示来自服务端（401/404 等）会按中文说明展示。

## 8. 与代码/接口对应

| 能力 | 逻辑接口 |
| --- | --- |
| 服务商预设 | `App.getModelProviders()` → `[{id,name,baseUrl,exampleModel,note,keyRequired}]` |
| 结构化指南 | `App.getModelGuide()` → `{title,principle,steps,capabilities,limits,errors,providers}` |
| 密钥 CRUD | `App.getApiKeys/saveApiKey/deleteApiKey/setDefaultApiKey/testApiKey` |
| 按 Key 拉模型 | 模型选择器「从 API 获取」→ `refreshModelsFromApi` → 非默认 Key 走 `validateKeyWith`，结果写入该 Key 的模型缓存；`App.getModelsForKey(keyId?)` |
| 每会话 Key | `App.pickChatKey(keyId)`、`chat.keyId` |
| 每会话人设 | `App.getChatPersona/saveChatPersona/resetChatPersona/importPersonaToChat`、`chat.persona` |
| 本地/内网判定 | `App.isLocalBaseUrl(baseUrl)` |
