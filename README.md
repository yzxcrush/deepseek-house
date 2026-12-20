# DeepSeek House

**DeepSeek House** 是一个把 DeepSeek 变成「手机端本地 Agent 工作站」的安卓第三方客户端：**Telegram 风格界面 + AI 工具调用 + MCP 远程工具 + 插件生态 + 本地记忆 + 工作台三栏**。纯 **Java + WebView** 实现，不用 Gradle/Kotlin/AndroidX，可在 Termux 里手工构建。

一句话：**它不只会聊天——AI 可以在你手机上读写文件、执行终端命令、通过 MCP 调用 Termux 构建服务，让「AI 自己把 APK 打包出来」在手机上成为现实。**

> 非官方项目，与 DeepSeek 官方无关。API Key 仅保存在本机，直接与 `api.deepseek.com` 通信。

## 📱 简介

- **形态**：单 Activity + WebView（HTML/CSS/JS 前端）+ Java 原生桥接；深色 Telegram 风格 UI，支持壁纸、气泡分组、抽屉、表情面板
- **对话**：流式输出、推理过程折叠、Markdown/代码块、多会话、置顶/归档/搜索、智能体预设、备份恢复、对话分支、引用来源卡
- **Agent 工具**：5 个内置工具（读写文件 / 列目录 / 执行 shell / HTTP GET）+ 风险分级（low 直接执行、mid 首次确认、high 每次确认）+ SQLite 审计日志 + 工作区路径白名单
- **工作台**：文件树抽屉/宽屏固定栏、文件预览、底部终端（可拖拽）、全局构建任务面板、工具调用卡片（参数/状态/结果）
- **MCP**：内置 MCP Client（JSON-RPC 2.0 / streamable-http / 自动重连 / 心跳），可连接 Termux 里的 Python MCP Server，获得 `pack_apk`、`decompile_apk`、`repack_apk`、`run_gradle`、`run_shell`、`list_workspace` 等能力；**`pack_apk` 已实测可在手机上直接构建本 App**
- **插件生态**：HousePlugin 生命周期（onLoad/onUnload/tools/uiSlots）、插件市场（SHA-256 + HMAC 校验）、侧边栏面板、内置示例插件
- **记忆**：SQLite 存会话摘要 / 长期偏好 / 项目记忆，自动注入 systemPrompt；上下文超过预算 80% 自动摘要压缩
- **移动端集成**：图片消息（拍照/相册 + 全屏预览）、生成期前台通知 / 后台完成通知、其他 App 分享进入、应用锁 + AES-GCM 本地加密
- **可选 Root**：设置里开启后，终端与 `run_shell` 通过 `su` 执行（需 KernelSU/Magisk 授权；未授权时自动关闭，不影响其他功能）
- **液态玻璃 / 毛玻璃**：仿酷安液态玻璃（背景模糊 + 高光边缘 + 流动光泽）；Android 12 以下或 WebView 不支持背景模糊时自动降级为毛玻璃，兼顾低版本性能
- **开源与构建**：MIT；`aapt → javac → d8 → zipalign → apksigner` 手工链，Termux 可直接构建；GitHub Actions 自动出包并发布 Release


<p align="center">
  <img src="docs/icon.png" width="120" alt="DeepSeek House icon">
</p>

## ✨ 功能

- **多会话聊天**：会话列表抽屉、置顶、重命名、删除、搜索、导出 Markdown
- **流式输出**：SSE 逐 token 渲染，可随时停止；停止后保留已生成内容
- **推理模型**：`deepseek-reasoner` 的思考过程折叠展示
- **Telegram 式界面**：会话列表为首屏（头像 / 最后消息 / 时间 / 置顶分组）、右下角 FAB 新建对话、
  对话页从右侧推入；气泡尾巴与连续消息分组、时间与已读双勾、输入栏附件/表情/实心发送钮、
  表情面板、Android 水波纹、顶栏滚动阴影、220ms 抽屉动画
- **聊天壁纸**：由作者相册第一张照片重度模糊衍生的深蓝抽象壁纸（`scripts/make_wallpaper.py` 可复现）
- **Markdown**：代码块（语言标签 + 一键复制）、表格、引用、列表、链接
- **插件系统**：内置计算器 / 时间 / 网页抓取 / 提示词模板；支持安装任意 `.js` 插件，
  插件可注册**斜杠命令**与**模型工具**（function calling），模型可自动调用插件
- **登录与设置**：多 API Key、自定义 Base URL（兼容自建/中转 endpoint）、**任意 OpenAI 兼容模型**（DeepSeek/OpenAI/OpenRouter/硅基流动/Kimi/智谱/通义/Groq/Ollama 等）、温度、最大 token、系统提示词
- **接入其他模型**：9 个服务商预设、按密钥拉取 `/models`、每会话独立密钥与人设；详见 [docs/MODELS.md](docs/MODELS.md)
- **Agent 工具调用**：函数调用循环（最多 5 轮）、工具结果卡片、危险操作确认弹窗、审计日志
- **MCP 远程工具**：MCP 服务器管理页、连接状态/工具发现、构建进度卡与日志流
- **插件市场**：https 索引、SHA-256/HMAC 校验、安装/更新/卸载、插件侧边栏面板
- **记忆与上下文**：长期偏好/项目记忆/会话摘要、80% 自动压缩、记忆管理页
- **工作台**：三栏布局（宽屏）+ 可拖拽终端 + 构建任务面板
- **图片与系统集成**：拍照/相册发图、前台服务通知、分享进入、应用锁、本地加密
- **可选 Root 模式**：终端/命令以 root 执行（KernelSU/Magisk 授权后）
- **零依赖前端**：无 CDN、无外部字体图片，离线可用

## 📦 安装

1. 从 [Releases](../../releases) 下载 `DeepSeekHouse-3.5.0.apk`
2. 手机允许「安装未知来源应用」后安装
3. 打开 App → 填入 DeepSeek API Key（[platform.deepseek.com](https://platform.deepseek.com/api_keys)）→ 开始使用

也可以自行从源码构建（见下）。签名密钥随仓库提供（`keystore/dsh-release.keystore`，密码 `deepseekhouse`），
因此所有构建产物的签名一致，可直接覆盖升级。

## 🛠 构建

本项目**不使用 Gradle**，使用 Android SDK 的原始工具链（`aapt → javac → d8 → zipalign → apksigner`），
因此可以在 **Termux（手机端）** 或任何装了 Android SDK 的机器上构建。

```bash
# Termux（需要：openjdk-17 aapt d8 apksigner zipalign python3）
ANDROID_JAR=/path/to/android.jar bash scripts/build.sh

# Linux / CI（已安装 SDK，ANDROID_HOME 指向 SDK）
ANDROID_HOME=$ANDROID_HOME bash scripts/build.sh
```

产物：`dist/DeepSeekHouse-3.5.0.apk`

### 云端构建（GitHub Actions）

推 tag 或手动触发 `Build & Release APK` workflow 即可：

```bash
git tag v2.2.0 && git push origin v2.2.0
```

CI 会自动：静态契约检查 → JS 语法/冒烟测试 → 构建 APK → `apksigner verify` → 上传 artifact →
创建 Release 并附上 APK 与 SHA256。手机上直接从 Release 下载安装即可。

## 🤖 Agent 工作站（P1，v2.2.0）

从「聊天客户端」升级为手机端本地 Agent 工作站的第一阶段，**纯 Java + 现有手工构建链，无 Gradle/AndroidX**：

- **函数调用框架**：`ToolRegistry` 注册/注销工具，自动注入 `tools` 请求；5 个内置工具（`read_file` / `list_dir` / `write_file` / `run_shell` / `http_get`），风险分级 `low/mid/high`：low 直接执行、mid 会话内首次确认、high 每次确认（风险弹窗），拒绝也写审计
- **安全与审计**：所有工具调用写入 SQLite 审计库（时间/工具/参数/结果/是否确认）；`PathPolicy` 路径白名单（工作区 canonical 前缀、拒绝 `..` 与 symlink 越界）；可选的 All-Files-Access 授权
- **工作区**：默认 `Android/data/com.deepseekhouse.app/files/workspace`，可切换到 `/sdcard/house-workspace`；聊天页「文件」抽屉 = 目录树 + 文件预览；底部「终端」面板 = 输入命令 → `/system/bin/sh` 执行 → 实时输出
- **工具调用可视化**：消息流里显示工具卡片（工具名/参数摘要/状态：等待确认/成功/失败/已拒绝/结果折叠）

## 🔓 Root 模式（v2.4.0，可选）

- 设置页新增「Root 模式（终端 / run_shell）」开关与状态行；开启前自动 `su -c id` 检测
- 开启后：App 内置终端、AI 的 `run_shell` 工具通过 `/system/bin/su -c` 执行，可读写 root 路径
- 前提：设备已 root（KernelSU/Magisk），并在 root 管理器里**允许「DeepSeek House」**（未授权时开关会提示并保持关闭）
- 也可不改 App：用 `su` 启动 `termux-mcp/server.py`，通过 MCP 的 `run_shell` 获得 root（见 termux-mcp/README.md）

## 🤖 Bot 集成（v3.0.0 / v3.1.0）

- **Telegram Bot**：@BotFather token，收发消息 + AI 自动回复
- **QQ 官方机器人（v3.1.0）**：QQ 开放平台 AppID + ClientSecret（可开沙箱）；支持鉴权、列出机器人所在**频道/子频道**、发送频道消息；群/私聊需要 openid（需后续 WebSocket 网关）
- **QQ OneBot**：本地 NapCat / Shamrock 的 Base URL + Access Token，支持主动发送/查好友


- **设置 → 机器人 → 添加机器人**，在弹窗里填 Token / Key：
  - **Telegram Bot**：填 @BotFather 给的 token → 保存并连接 → 显示 @bot 用户名
  - **QQ OneBot**：填本地 OneBot 服务（NapCat / Shamrock 等）的 Base URL 与 Access Token
- 连接后：AI 获得 `bot_send_message` / `bot_get_recent` / `bot_list_targets` 工具，可主动发消息、读取最近消息、按会话回复
- **自动回复**（默认关闭）：机器人收到消息后自动调 DeepSeek 生成回复；支持白名单、每会话冷却（默认 8s）、每小时上限（默认 60 条），需二次确认风险提示
- Token 仅存本机设备私有存储，列表/日志均掩码，备份自动剔除
- 说明：Telegram 为官方 Bot API（合规）；QQ 走 OneBot（NapCat/Shamrock 等），仅支持主动发送/查询，接收需 OneBot 端反向 WS/HTTP（后续可加）；不做个人 QQ 号协议外挂

## 🛍 官方插件市场（market/）

- 托管在仓库 `market/`：`index.json` 索引 + `plugins/*.js` 插件源码，通过 `raw.githubusercontent.com` 分发，无需额外服务器
- 索引包含每个插件的 `sha256` 与 `hmac`（与 App 内置密钥一致），安装前双重校验
- 首批官方插件：翻译助手、天气查询、IP 信息查询、提示词库（均可直接安装）
- App 内「设置 → 插件市场」默认加载官方索引，可搜索/按分类筛选/一键安装更新卸载；也支持填写自定义索引 URL
- 生成索引：`python3 scripts/make_market.py`

## 🔭 Agent 可观测性与成本（v2.6.0）

- **运行轨迹时间线**：按会话记录思考摘要 → 工具调用（名称/参数/风险/确认状态）→ 工具结果（成功/失败/耗时/摘要），可搜索、可折叠，失败红色标记
- **Trace 导出与重放**：一键导出 JSON；单条工具记录可「用同样参数重放」
- **斜杠命令**：`/new /clear /model /export /audit /trace /cost /mcp /workbench /stop /help`
- **用量与成本**：按会话/天/周/月统计 token 与估算费用（CNY），按模型拆分，预算 80% 黄色告警 / 超限红色提示
- **工具权限策略**：每个工具可设 自动 / 首次确认 / 每次确认 / 禁止，策略优先于默认风险等级
- **审计导出**：审计日志导出 JSON / CSV

## 🧩 插件生态与记忆（P3，v2.2.0）

- **HousePlugin 插件系统**：生命周期 `onLoad/onUnload/tools()/uiSlots()`，从 App 私有插件目录（复制即装）或 `/sdcard/house-plugins` 加载 JS 插件；manifest 校验（id/name/version/author/tools/permissions）；单个插件异常隔离；插件可注册工具与**侧边栏面板**（uiSlots），示例见 `docs/examples/house-plugin-file-manager.js`
- **插件市场**：https 索引 JSON（`{version,plugins:[{id,name,version,author,description,url,sha256,hmac,tags}]}`）→ 拉取/安装/更新/卸载；安装前 **SHA-256 + HMAC 双重校验**，校验失败不落盘
- **记忆系统**：SQLite 存储会话摘要 / 长期偏好 / 项目记忆；每次请求自动注入 system prompt；超过上下文预算 80% 时自动摘要旧消息并保留最近对话，消息流显示「已压缩」提示
- 已内置示例插件与文档：`docs/PLUGINS.md`

## 🖥 工作台与移动端 AI 工作站收尾（P4，v2.3.0）

- **工作台三栏**：聊天顶栏「工作台」开关，宽屏/横屏下左侧固定文件树、中间对话、底部终端（可拖拽高度并记忆）；手机竖屏保持抽屉模式
- **全局构建任务面板**：聚合 `pack_apk`/`repack_apk`/`decompile_apk`/`run_gradle` 等构建任务，进度条 + 日志，实时状态（构建中/完成/失败）
- **图片消息**：拍照/相册 → 缩略图待发送 → 气泡图片网格与全屏预览；请求自动使用 `content` 数组（`image_url`）
- **系统集成**：生成期前台服务通知、完成通知（后台时）、从其他 App 分享文本/图片直接进入新会话
- **应用锁 + 本地加密**：指纹/密码锁开关；启用后 localStorage 以 AES-GCM 加密（密钥来自 Android Keystore 包裹的随机密钥）

路线图：P2 = MCP Client（JSON-RPC 2.0 / streamable-http）+ Termux 构建服务（pack_apk 等）；P3 = 插件系统（HousePlugin / 市场 / HMAC）+ 记忆与上下文压缩；P4 = 三栏 UI 与构建进度。

## 🧩 接入其他模型（不限于 DeepSeek）

DeepSeek House 使用 **OpenAI 兼容协议**（`POST {Base URL}/chat/completions`，`Authorization: Bearer <API Key>`，SSE 流式返回）调用模型。只要服务商提供 OpenAI 兼容接口，填入 **Base URL + API Key + 模型 ID** 即可使用，不限于 DeepSeek。应用**不会发送任何 DeepSeek 专有请求字段**，推理内容（`reasoning_content`/`reasoning`）、工具调用、图片视觉都按标准 OpenAI 格式处理。

### 9 个服务商预设

| 服务商 | Base URL | 模型示例 | Key |
| --- | --- | --- | --- |
| DeepSeek | `https://api.deepseek.com` | `deepseek-chat` / `deepseek-reasoner` | 必填 |
| OpenAI | `https://api.openai.com/v1` | `gpt-4o-mini` | 必填 |
| OpenRouter | `https://openrouter.ai/api/v1` | `openai/gpt-4o-mini`（也可 `anthropic/claude-3.5-sonnet:beta`） | 必填 |
| 硅基流动 | `https://api.siliconflow.cn/v1` | `deepseek-ai/DeepSeek-V3` | 必填 |
| Kimi（月之暗面） | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` | 必填 |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` | `glm-4-flash` | 必填 |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` | 必填 |
| Groq | `https://api.groq.com/openai/v1` | `llama-3.3-70b-versatile` | 必填 |
| 本地 Ollama | `http://127.0.0.1:11434/v1` | `llama3.2` | 可留空 |

> 也支持任意自建/中转 OpenAI 兼容网关；应用内「设置 → API 密钥 → 添加密钥」的「服务商」下拉可直接填好 Base URL 与模型示例，并可在应用内打开「接入其他模型」指南。

### 使用步骤

1. **设置 → API 密钥 → 添加密钥**：选择服务商预设（或手填 Base URL），填入 API Key 与模型（可留空）；保存后可点「测试连接」。
2. **拉取模型列表**：在模型选择器中点「从 API 获取」，应用会按**当前会话所用密钥**的 Base URL 请求 `/models` 并把结果写回该密钥的模型目录；也可以直接输入模型 ID。
3. **选择模型**：选中后写入当前会话 `chat.model` 与全局默认 `prefs.model`；新会话默认沿用，可在模型选择器随时切换。
4. **每会话独立**：每个会话可在「本会话设置」中选择独立的 API 密钥与人设，不同会话可同时使用不同服务商/模型。
5. **本地/内网免 Key**：Base URL 为 `127.0.0.1`、`localhost`、`10.x`、`192.168.x`、`172.16-31.x`、`[::1]` 时允许不填 Key（不填 Key 时不发送 Authorization；也可填任意占位如 `ollama`，不会写入备份）。

### 支持能力与限制

- ✅ 流式输出、系统提示词、温度、最大 tokens、`/models` 拉取、多会话/多密钥路由。
- ✅ 工具调用（OpenAI `tools` 字段）与图片（`image_url` 多模态 content）：**取决于所选模型/服务商是否支持**。
- ✅ 非 DeepSeek 的推理字段（`reasoning_content` / `reasoning`）可折叠展示；不依赖 DeepSeek 专有参数。
- ⚠️ 仅支持 OpenAI 兼容协议：**Anthropic（Claude）原生、Gemini 原生协议不兼容**，请经 OpenRouter 或 LiteLLM 等兼容代理转发。
- ⚠️ Ollama 等本地服务需运行在同一设备/可访问内网；公网服务请使用 https，不要把 Key 发往不可信地址。
- 模型名最长 160 字符，支持斜杠/冒号/版本后缀（如 `anthropic/claude-3.5-sonnet:beta`）；备份与 localStorage 不含 Key/Base URL 明文。

### 常见错误排查

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| **401** 鉴权失败 | Key 错误/过期，或 Key 与 Base URL 服务商不匹配 | 重新粘贴对应服务商的 Key；本地服务可留空；用「测试连接」核对 |
| **404** 地址不存在 | Base URL 路径不对（缺 `/v1`、`/v4`、`/compatible-mode/v1` 等） | 对照上表修正 Base URL（OpenAI 兼容一般以 `/v1` 结尾） |
| **model_not_found** / 模型不存在 | 模型 ID 拼写错误、账号无权限、未用 `vendor/model` 格式 | 点「从 API 获取」从 `/models` 选可用模型，或核对服务商文档的精确 ID |
| 400 参数错误 | 温度/最大 tokens 超出该模型范围，或模型不支持工具/图片 | 调整温度/tokens；关闭图片或换支持视觉/function calling 的模型 |
| 无法连接本地 Ollama | 服务未运行、地址/端口不对、设备网络隔离 | 确认 `ollama serve` 与 `http://127.0.0.1:11434/v1`；内网设备填局域网 IP 并放行端口 |

更详细的原理、各服务商说明与示例见 [docs/MODELS.md](docs/MODELS.md)。应用内也可从「设置 → 密钥页/模型选择器」打开 **接入其他模型指南**。

## 🧩 插件

应用内「插件」页 → 安装 → 粘贴代码或选择 `.js` 文件。插件可以：

- 注册斜杠命令（如 `/calc 2+3*4`）
- 注册模型工具（function calling，模型会自己决定何时调用）
- 订阅发送/响应钩子

开发文档见 [docs/PLUGINS.md](docs/PLUGINS.md)，示例见 [docs/examples/example-plugin.js](docs/examples/example-plugin.js)。

```js
DSPlugins.register({
  id: "user.hello", name: "打招呼", version: "1.0.0",
  builtin: false, description: "示例插件",
  commands: [{ name: "hello", description: "打个招呼",
    run: async (ctx, args) => `你好，${args || "世界"}！` }],
});
```

## 🏗 项目结构

```
app/
  AndroidManifest.xml
  src/main/java/com/deepseekhouse/app/   # MainActivity / JsBridge / ApiClient / PluginStore / Prefs
  res/                                    # 图标、颜色、主题、字符串
  assets/web/                             # 全部 UI（HTML/CSS/JS，WebView 加载）
    index.html  css/  js/{app,ui,bridge,store,api,markdown,util,plugins,plugins_builtin}.js
scripts/
  build.sh          # 打包流水线
  make_icons.py     # 从照片生成各分辨率图标
  check-assets.sh   # 资产/契约静态检查
  qa/               # jsdom 冒烟测试
docs/               # 插件文档、QA 文档
```

## 🖼 界面预览

<p align="center">
  <img src="docs/preview-telegram.jpg" width="420" alt="Telegram 风格界面预览（壁纸 candidates 与气泡可读性）">
</p>

## 💧 水印 / 署名

应用内多处以 **@惜白.** 作为水印署名：聊天界面右下角、登录页、侧边栏底部、设置「关于」、导出的 Markdown 结尾。
本项目由 **@惜白.**（GitHub: [yzxcrush](https://github.com/yzxcrush)）定制并完全开源。

## 🔒 隐私与安全

- API Key 仅存储在本机 `SharedPreferences`，仅用于请求 `Authorization: Bearer` 头，不写日志、不上传
- 会话数据保存在应用私有目录（localStorage），不离开设备
- 插件为用户主动安装的本地 JS，**只安装可信来源的插件**；插件网络请求默认仅允许 `https`
- 仓库内的签名密钥仅用于本应用的个人构建（公开仓库中一并开源，便于任何人复现同签名构建）；
  它**不是秘密**，只用于保证本项目的版本可覆盖升级，请勿复用到其它应用
- 若你自行 fork 并发布，请务必重新生成自己的签名密钥（见 `scripts/build.sh`）

## 📄 License

MIT — 见 [LICENSE](LICENSE)。由 **@惜白.** 定制。
图标素材来自作者本人提供的照片，仅用于本应用图标。
