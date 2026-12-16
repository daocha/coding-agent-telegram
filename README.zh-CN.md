<div align="center">
  <img width="600" alt="Coding Agent Telegram" src="https://github.com/user-attachments/assets/aca106f8-0d64-40e9-94d9-2542da5dfde9" />
  <h1>Claude Code / Codex / Copilot Coding Agent Telegram 🚀</h1>
  <p>
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.md">English</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.de.md">Deutsch</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.fr.md">Français</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.ja.md">日本語</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.ko.md">한국어</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.nl.md">Nederlands</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.th.md">ไทย</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.vi.md">Tiếng Việt</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.zh-CN.md">简体中文</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.zh-HK.md">繁體中文（香港）</a> |
    <a href="https://github.com/daocha/coding-agent-telegram/blob/main/README.zh-TW.md">繁體中文（台灣）</a>
  </p>
  <p><strong>轻量、多 Bot、多会话、多任务、7x24 AI Coding Agent</strong></p>
  <p>通过 Telegram 随时随地控制你本机上的 AI Coding Agent。</p>
  <p>
    <img src="https://img.shields.io/badge/stability-experimental-orange.svg" alt="Experimental" />
    <a href="https://opensource.org/licenses/MIT">
      <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" />
    </a>
    <a href="http://github.com/daocha/coding-agent-telegram/releases/latest">
      <img src="https://img.shields.io/github/v/release/daocha/coding-agent-telegram?label=Latest&color=green" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/python-3.9+-blue" alt="Python 3.9+" />
  </p>
</div>

<table border="0">
   <tr>
   <td border="0">

   ## ✨ 为什么使用它
  - ✅ 轻量：没有重型框架，行为清晰可见
  - ✅ 多 Bot：支持多个聊天、多个会话
  - ✅ 使用 Telegram 控制 Codex / Copilot / Claude Code CLI
  - ✅ 可以在代码块中轻松查看 agent 回复和改动文件
  - ✅ agent 工作时也能继续排队后续问题
  - ✅ 支持 ✏️ 文本、🌄 图片和 🎙️ 语音消息

   ## 🔁 设备与会话无缝切换

  你可以先在 Telegram 中开启一个会话，之后在电脑上继续同一个 Codex/Copilot/Claude Code CLI 会话，不需要折腾。使用 `/switch` 也可以在 Telegram 和命令行之间无缝切换。
  
  - 使用 `/switch` 继续本地会话
  - 也支持历史会话

   ## 🛠️ 典型本地流程
   ```bash
   coding-agent-telegram # 或运行 ./startup.sh
   ```

   ##### 在 Telegram 中：

   ```text
   /project my-project
   /new
   Fix the failing API test in the current project
   ```

   </td>
   <td width="350" border="0">
   <img src="https://github.com/user-attachments/assets/54e8745b-a0d4-48ff-b0d8-178198d00a3d" />
   </td>
   </tr>
</table>

→ 一行命令安装： 
```
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

<table>
   <tr>
   <td width="65%" valign="top">

   ## 🔐 安全性

- 通过 `ALLOWED_CHAT_IDS` 对私聊进行白名单控制
- 每个项目同一时间只允许一个活动 agent，减少冲突写入
- 敏感文件的 diff 会被隐藏
- API keys、tokens、`.env` 值、证书、SSH keys 以及类似秘密输出在发回 Telegram 前会被脱敏
- 运行时应用数据保存在 `~/.coding-agent-telegram` 下
- 现有文件夹在执行会修改内容的 Git 操作前，可能需要先确认 trust
- 服务器不会发出隐藏的外部请求，一切都由你掌控。
- 默认在 Codex 的 sandbox 中运行（`workspace-write`），因此你不需要授予 `danger-full-access`。sandbox 会阻止写入 `.git`、网络访问以及在项目之外写入；这意味着什么以及如何调整，请参阅常见问题
- Claude Code 集成支持可配置的权限模式以及工具允许/拒绝列表
   </td>
   <td width="35%" valign="top">

   ## ✅ 运行要求

启动服务器前，请确保你已准备好：

- Python 3.9 或更高版本
- 通过 _@BotFather_ 创建的 Telegram bot token
- 你的 Telegram chat ID
- 已在本地安装 Codex CLI 和/或 Copilot CLI 和/或 Claude Code CLI
- [安装 Codex CLI](https://developers.openai.com/codex/cli)
- [安装 Copilot CLI](https://github.com/features/copilot/cli)
- [安装 Claude Code CLI](https://code.claude.com/docs/en/quickstart)
- [可选] Whisper、ffmpeg
   </td>
   </tr>
</table>

## 🦞 如果我已经有 Openclaw，为什么还需要它？
Openclaw 功能非常完整，也内置了名为 Pi-Agent 的 agent loop，适合更丰富、更广泛的使用场景。我自己也很喜欢 Openclaw，以前也用它来写代码。不过对纯 coding 来说，它并不总是最佳选择，因为内置的大型 system prompt 和额外 context 有时会让模型更容易分心。Claude Code / Codex / Copilot 在 coding 场景下通常仍然更高效、更准确、更不容易跑偏，也更直接。这个项目刻意保持简单，只集成 Codex / Copilot / Claude Code CLI，所以你是在直接把任务交给 Codex / Copilot / Claude Code。

## 🆚 如果我已经有 Claude Code + Telegram Plugin，为什么还需要它？

| 功能 | Claude Code + 官方 Telegram Plugin | coding-agent-telegram（支持 Claude） |
|------|------------------------------------|--------------------------------------|
| 通过 Telegram 与 AI 对话 | ✅ | ✅ |
| 编辑本地代码并执行命令 | ✅ | ✅ |
| 需要预先启动一个 CLI 会话 | **是** | **否**（自动启动或恢复会话） |
| 支持多个 AI 提供商 | ❌ 仅支持 Claude | ✅ Claude Code、Codex CLI、GitHub Copilot CLI |
| 通过 Telegram 管理项目 | ❌ | ✅ `/project` |
| 通过 Telegram 管理分支 | 手动执行 Git 命令 | ✅ `/branch` 工作流 |
| 创建和切换会话 | 仅限当前活动的 Claude 会话 | ✅ `/new`、`/switch`、`/current`、`/compact` |
| 恢复已有的本地 CLI 会话 | ❌ | ✅ |
| 跨设备持续使用同一个会话 | 有限制 | ✅ |
| 防止多个 Agent 同时修改同一工作区 | ❌ | ✅ 防止多个 Agent 同时修改同一个项目 |
| Agent 忙碌时的任务队列 | ❌ | ✅ |
| 独立的文件系统快照与 Diff | ❌ | ✅ |
| 在 Telegram 中查看结构化文件 Diff | ❌ | ✅ |
| Secret 和敏感 Diff 过滤 | ❌ | ✅ |
| 内置 Git 工作流（pull / push / commit） | 手动操作 | ✅ |
| 支持多个 Bot | 需要运行多个实例 | ✅ 由单个服务器统一管理 |
| 项目级状态管理 | ❌ | ✅ |
| 与 AI 提供商无关的架构 | ❌ | ✅ |

> **核心区别**
>
> 官方 Claude Code Telegram Plugin 会将 Telegram 连接到**一个已经运行中的 Claude Code 会话**。
>
> **coding-agent-telegram** 则充当一个 **Telegram Control Plane（控制平面）**，通过统一的界面管理项目、分支、会话、Git 工作流以及多个 Coding Agent（Claude Code、Codex CLI、GitHub Copilot CLI）。

### 🏛️ 架构

#### Claude Code + Telegram Plugin

```text
Telegram
    │
    ▼
Claude Code Channel
    │
    ▼
一个正在运行的 Claude Code 会话
```

#### coding-agent-telegram

```text
Telegram
    │
    ▼
coding-agent-telegram
    │
    ├── Claude Code
    ├── Codex CLI
    └── GitHub Copilot CLI
           │
           ▼
项目 • 分支 • 会话 • 队列 • Git • Diff • Secret 过滤
```

## 🚀 快速开始

### 方案 A：一行启动脚本
```bash
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

### 方案 B：通过 `pip` 从 PyPI 安装
```bash
pip install coding-agent-telegram
coding-agent-telegram
```

已安装的 `coding-agent-telegram` 命令包含与 `./startup.sh` 相同的轮询看门狗：bot 崩溃或 Telegram 心跳过期后会自动重启；DNS 或网络不可用时会采用退避策略重试。

### 方案 C：从克隆的仓库运行
```bash
git clone https://github.com/daocha/coding-agent-telegram
cd coding-agent-telegram
./startup.sh
```

### 🌐 启动 Bot Server
##### 首次运行时，应用会创建 env 文件，并告诉你需要填写哪些字段。
##### 更新 env 文件后，再次运行：
```bash
# 如果你使用方案 A 或方案 B，则运行
coding-agent-telegram

# 如果你使用方案 C，则再次运行此命令
./startup.sh
```

## 🎙️ [可选] 语音转文字功能：准备本地 OpenAI-Whisper 依赖

这部分用于可选启用 Telegram 语音消息的本地 Whisper 语音转文字功能。音频文件最大限制为 `20 MB`。

```bash
# 如果你是通过 pip 安装
coding-agent-telegram-stt-install

# 如果你是从克隆的仓库运行
./install-stt.sh
```

推荐的 env 设置：

```text
ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true
OPENAI_WHISPER_MODEL=base
OPENAI_WHISPER_TIMEOUT_SECONDS=120
```

说明：

- Whisper 会在首次使用时自动把所选模型下载到 `~/.cache/whisper`。
- 如果你选择 `OPENAI_WHISPER_MODEL=turbo`，第一次语音转写更容易在 `large-v3-turbo.pt` 仍在下载时触发超时。
- 语音消息转写完成后，bot 会先把识别出的文本回传到 Telegram，再把它交给 agent。这样更方便排查识别错误。

## 🔑 Telegram 设置

### 获取 Bot Token

1. 打开 Telegram，并与 `@BotFather` 开始聊天。
2. 发送 `/newbot`。
3. 按提示设置：
   - 显示名称
   - 以 `bot` 结尾的 bot 用户名
4. BotFather 会返回一个 HTTP API token。
5. 把这个 token 填入 `~/.coding-agent-telegram/.env_coding_agent_telegram` 里的 `TELEGRAM_BOT_TOKENS`。

### 获取 Chat ID

最可靠的方法是使用你自己的 bot token 调用 Telegram 的 `getUpdates` API。

1. 与你的 bot 开始聊天，并发送一条消息，例如 `/start`。
2. 在浏览器中打开以下 URL，并替换 `<BOT_TOKEN>`：

```text
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

3. 在 JSON 响应中找到 `chat` 对象。
4. 复制其中数值型的 `id` 字段。
5. 将该值填入 `~/.coding-agent-telegram/.env_coding_agent_telegram` 中的 `ALLOWED_CHAT_IDS`。

说明：

- 私聊的 chat ID 通常是正整数。
- 如果 `getUpdates` 返回空结果，请先再给 bot 发一条消息，然后重试。

## 📨 支持的消息类型

bot 当前接受：

- 文本消息
- 图片
- 当 `ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true` 且已安装本地 Whisper 依赖时的语音消息和音频文件
- Codex 和 Claude Code 会话支持文本和图片；Copilot 会话目前只支持文本。所有提供方均不支持视频

## 🤖 Telegram 命令

<table>
  <tr>
    <td width="332"><code>/start [session_name]</code></td>
    <td>从头开始一个全新任务。机器人会先询问会话名称（选择<b>使用自定义会话名称</b>后输入名称，或选择<b>使用默认会话名称</b>），然后依次引导你选择提供方、项目和分支，最后创建新会话。项目按钮会分页列出 <code>WORKSPACE_ROOT</code> 下一级的非隐藏子文件夹。如果直接带上 <code>session_name</code>，则跳过名称询问。</td>
  </tr>
  <tr>
    <td width="332"><code>/provider</code></td>
    <td>为新会话选择提供方。该选择会按 bot 和 chat 保存，直到你手动修改。</td>
  </tr>
  <tr>
    <td><code>/model</code></td>
    <td>从当前提供方的模型列表中，为活动会话选择模型。选择会保存在该会话的 <code>state.json</code> 中，并在每次恢复会话时使用。开始新会话（<code>/new</code>、切换到新会话的 <code>/switch</code> 或 <code>/compact</code>）时，始终会重置为提供方配置的默认模型。</td>
  </tr>
  <tr>
    <td><code>/model &lt;model_id&gt;</code></td>
    <td>设置不在精选列表中的特定模型 ID。如果它尚未是已知选项，bot 会先通过一次性只读调用测试 CLI，确认该 ID 确实被接受后才保存。若 CLI 拒绝，错误会返回到聊天，且不会保存任何设置。</td>
  </tr>
  <tr>
    <td width="332"><code>/project &lt;project_folder&gt;</code></td>
    <td>设置当前 project 文件夹。如果文件夹不存在，应用会创建并标记为 trusted；如果已存在但仍是 untrusted，应用会明确要求确认 trust。</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;new_branch&gt;</code></td>
    <td>为当前 project 准备或切换 branch。如果 branch 已存在，bot 会把它当作 source candidate；否则会使用 repository 的 default branch 作为 source candidate。</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;origin_branch&gt; &lt;new_branch&gt;</code></td>
    <td>使用 <code>&lt;origin_branch&gt;</code> 作为 source candidate 来准备或切换 branch。无论哪种形式，bot 之后只会提供实际存在的 source choices：<code>local/&lt;branch&gt;</code> 和 <code>origin/&lt;branch&gt;</code>。如果只存在其中一个，就只显示那个；如果两个都不存在，bot 会提示缺少 branch source。</td>
  </tr>
  <tr>
    <td width="332"><code>/current</code></td>
    <td>显示当前 bot 和 chat 的活动会话。</td>
  </tr>
  <tr>
    <td><code>/status</code></td>
    <td>显示各 provider 的配额使用情况：5小时和每周使用率百分比，以及重置时间。绝不会产生付费 API 调用：Codex 始终是免费的本地查询，Claude 的数据也只会复用你最近一次通过 bot 产生的真实 Claude 使用记录，显示为”最近一次观测于 X 前”（仅适用于通过 OAuth 登录的 Pro/Max 账户）。两个窗口分别独立追踪：如果某个窗口已经过了重置时间（或从未被观测到），即使另一个窗口仍有最新数据，它也会显示为 N/A，直到你下一次使用 Claude 时才会刷新。Copilot 没有支持此功能的 API，因此会显示为不可用。</td>
  </tr>
  <tr>
    <td width="332"><code>/new [session_name]</code></td>
    <td>为当前项目创建新会话。如果省略名称，bot 会使用真实的会话 ID。若缺少提供方、项目或 branch，bot 会引导你完成缺失步骤。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch</code></td>
    <td>显示最新的会话，按从新到旧排序。列表同时包含 bot 管理的会话和当前项目的本地 Codex/Copilot/Claude Code CLI 会话。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch page &lt;number&gt;</code></td>
    <td>显示已保存会话的其他页。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch &lt;session_id&gt;</code></td>
    <td>通过 ID 切换到指定会话。如果你选择本地 CLI 会话，bot 会把它导入状态并从那里继续。</td>
  </tr>
  <tr>
    <td width="332"><code>/compact</code></td>
    <td>从当前活动会话创建一个新的压缩会话，并切换到该会话。</td>
  </tr>
  <tr>
    <td width="332"><code>/commit &lt;git commands&gt;</code></td>
    <td>在活动会话的项目内执行已校验的 <code>git commit</code> 相关命令。仅当 <code>ENABLE_COMMIT_COMMAND=true</code> 时可用。会修改内容的 Git 命令要求项目已 trusted。</td>
  </tr>
  <tr>
    <td width="332"><code>/diff</code></td>
    <td>显示活动会话项目里的已变更文件名，并分开列出已跟踪文件与未跟踪文件。已跟踪文件会附带 inline 按钮，可直接打开单个文件的 diff。</td>
  </tr>
  <tr>
    <td width="332"><code>/pull</code></td>
    <td>确认后，通过 Git 从 <code>origin</code> 拉取活动会话当前分支。适用时，bot 也会一并刷新默认分支。</td>
  </tr>
  <tr>
    <td width="332"><code>/push</code></td>
    <td>为当前活动会话通过 Git push 到 <code>origin &lt;branch&gt;</code>。push 前 bot 会要求确认。</td>
  </tr>
  <tr>
    <td width="332"><code>/log</code></td>
    <td>显示活动会话项目最近的五条 Git 提交。</td>
  </tr>
  <tr>
    <td width="332"><code>/reset</code></td>
    <td>选择 local 或 <code>origin</code> 上的默认/当前分支，然后确认执行 <code>git reset --hard</code>。远程目标会先被拉取。</td>
  </tr>
  <tr>
    <td width="332"><code>/abort</code></td>
    <td>中止当前 project 的 代理运行。如果还有 排队问题 在等待，bot 会询问是否继续处理。</td>
  </tr>
</table>

<h2>⚙️ 环境变量</h2>

<h3>主 env 文件路径：</h3>

<table>
  <tr>
    <td><code>CODING_AGENT_TELEGRAM_ENV_FILE</code></td>
    <td>如果你希望应用使用指定的 env 文件，请设置此项。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/.env_coding_agent_telegram</code></td>
    <td>默认的 env 文件位置。</td>
  </tr>
  <tr>
    <td><code>./.env_coding_agent_telegram</code></td>
    <td>仅当这个本地文件已经存在时才会使用。</td>
  </tr>
</table>

<h3>必填</h3>

<table>
  <tr>
    <td width="332"><code>WORKSPACE_ROOT</code></td>
    <td>包含你的项目目录的父文件夹。</td>
  </tr>
  <tr>
    <td width="332"><code>TELEGRAM_BOT_TOKENS</code></td>
    <td>以逗号分隔的 Telegram bot token。</td>
  </tr>
  <tr>
    <td width="332"><code>ALLOWED_CHAT_IDS</code></td>
    <td>允许使用该 bot 的 Telegram 私聊 chat ID，使用逗号分隔。</td>
  </tr>
</table>

<h3>常用设置</h3>

<table>
  <tr>
    <td width="332"><code>APP_LOCALE</code></td>
    <td>共享 bot 消息和命令说明所使用的 UI 语言。支持值：<code>en</code>、<code>de</code>、<code>fr</code>、<code>ja</code>、<code>ko</code>、<code>nl</code>、<code>th</code>、<code>vi</code>、<code>zh-CN</code>、<code>zh-HK</code>、<code>zh-TW</code>。</td>
  </tr>
  <tr>
    <td><code>DEFAULT_AGENT_PROVIDER</code></td>
    <td>新会话的默认提供方：<code>codex</code>、<code>copilot</code> 或 <code>claude</code>。默认：<code>codex</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_BIN</code></td>
    <td>用于启动 Codex CLI 的命令。应用程序会在初始化 <code>.env_coding_agent_telegram</code> 时尝试自动检测本地安装的 Codex 路径。您也可以使用 <code>which codex</code> 查看该路径。</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_BIN</code></td>
    <td>用于启动 Copilot CLI 的命令。应用程序会在初始化 <code>.env_coding_agent_telegram</code> 时尝试自动检测本地安装的 Copilot 路径。您也可以使用 <code>which copilot</code> 查看该路径。</td>
  </tr>
  <tr>
    <td><code>CLAUDE_BIN</code></td>
    <td>用于启动 Claude Code CLI 的命令。应用程序会在初始化 <code>.env_coding_agent_telegram</code> 时尝试自动检测本地安装的 Claude 路径。您也可以使用 <code>which claude</code> 查看该路径。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL</code></td>
    <td>可选的 Codex model 覆盖。留空则使用 Codex CLI 默认 model。示例：<code>gpt-5.4</code> <a href="https://developers.openai.com/codex/models" target="_blank">OpenAI Codex/OpenAI models</a></td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL</code></td>
    <td>可选的 Copilot model 覆盖。留空则使用 Copilot CLI 默认 model。示例：<code>gpt-5.4</code>、<code>claude-sonnet-4.6</code> <a href="https://docs.github.com/en/copilot/reference/ai-models/supported-models" target="_blank">GitHub Copilot supported models</a></td>
  </tr>
  <tr>
    <td><code>CLAUDE_MODEL</code></td>
    <td>可选的 Claude Code model 覆盖。
    留空则使用 Claude Code CLI 默认 model。
    示例：<code>sonnet</code>、<code>opus</code>、<code>haiku</code>
    <a href="https://code.claude.com/docs/en/model-config" target="_blank">Claude Code model configuration</a>
    </td>
  </tr>
  <tr>
    <td><code>CODEX_MODEL_CHOICES</code></td>
    <td>以逗号分隔的模型列表，供 Codex 的 <code>/model</code> 命令选用。未设置时，使用随附的 <code>.env.example</code> 中的值。</td>
  </tr>
  <tr>
    <td><code>COPILOT_MODEL_CHOICES</code></td>
    <td>以逗号分隔的模型列表，供 Copilot 的 <code>/model</code> 命令选用。未设置时，使用随附的 <code>.env.example</code> 中的值。</td>
  </tr>
  <tr>
    <td><code>CLAUDE_MODEL_CHOICES</code></td>
    <td>以逗号分隔的模型列表，供 Claude Code 的 <code>/model</code> 命令选用。未设置时，使用随附的 <code>.env.example</code> 中的值；若模板不可用，则使用 <code>sonnet,opus,fable,haiku</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_APPROVAL_POLICY</code></td>
    <td>每次运行时传递给 Codex 的 approval policy（<code>-c approval_policy=…</code>），会覆盖 <code>~/.codex/config.toml</code> 中的设置。默认：<code>on-request</code>，允许 Codex 请求超出 sandbox 的提权（escalation），然后由你 Codex 配置中的 <code>approvals_reviewer</code> 决定是否批准；本应用永远不会把审批提示转发到 Telegram。如果没有配置 reviewer，就没有任何主体可以批准请求，被阻止的操作仍会失败。<code>never</code> 表示 Codex 永远不会<i>请求</i>超出 sandbox 的权限，因此任何被 sandbox 阻止的操作都会立即失败。这两个值都<b>不会</b>解除任何 sandbox 限制。参见常见问题中的<i>“为什么 Codex 无法创建 branch……”</i>。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SANDBOX_MODE</code></td>
    <td>每次运行时传递给 Codex 的 sandbox mode（<code>-c sandbox_mode=…</code>），会覆盖 <code>~/.codex/config.toml</code> 中的设置。可选值：<code>read-only</code>、<code>workspace-write</code>、<code>danger-full-access</code>。默认：<code>workspace-write</code>：只允许在项目文件夹和临时文件夹内写入；<code>.git</code> 保持只读，网络访问关闭。创建新 session 时始终以 <code>read-only</code> 运行，不受此设置影响。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SKIP_GIT_REPO_CHECK</code></td>
    <td>如果启用，将始终跳过 Codex 的 trusted-repo 检查。</td>
  </tr>
  <tr>
    <td><code>CLAUDE_PERMISSION_MODE</code></td>
    <td>传递给 Claude Code 的 permission mode。可选值：<code>default</code>、<code>acceptEdits</code>、<code>plan</code>、<code>auto</code>、<code>dontAsk</code>、<code>bypassPermissions</code>、<code>manual</code>。默认：<code>bypassPermissions</code>（完全自主运行，因为没有交互式终端来确认提示）。</td>
  </tr>
  <tr>
    <td><code>CLAUDE_ALLOWED_TOOLS</code></td>
    <td>以逗号分隔的 Claude Code 工具允许列表，使用 Claude Code 的 permission rule 语法。示例：<code>Read,Edit,Bash(git *)</code></td>
  </tr>
  <tr>
    <td><code>CLAUDE_DISALLOWED_TOOLS</code></td>
    <td>以逗号分隔的 Claude Code 工具拒绝列表。示例：<code>Bash(rm *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_COMMIT_COMMAND</code></td>
    <td>启用 Telegram 的 <code>/commit</code> 命令。默认：<code>false</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>AGENT_HARD_TIMEOUT_SECONDS</code></td>
    <td>单次 代理运行 的硬超时。默认：<code>0</code>（关闭）。</td>
  </tr>
  <tr>
    <td width="332"><code>LONG_GAP_WARNING_ENABLED</code></td>
    <td>在恢复一个已经空闲一段时间<em>并且</em>已积累足够多 context（重新处理成本较高）的 session 之前，提醒用户 provider 的 prompt cache 很可能已经过期 —— 并提供按钮让你选择先 compact 还是直接继续。默认：<code>true</code>。参见下方 FAQ。</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_LONG_GAP_SECONDS</code></td>
    <td>Claude Code session 触发该提醒前的空闲阈值（秒）。默认：<code>3600</code>（1 小时，对应 Claude Code 的扩展 prompt-cache 保留窗口）。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_LONG_GAP_SECONDS</code></td>
    <td>Codex session 触发该提醒前的空闲阈值（秒）。默认：<code>3600</code>（1 小时，与 Claude 相同；OpenAI 并未为 Codex 公布基于空闲时间的 cache 失效数字，而且 Codex 自身的 cache 通常也比 Claude 更短命，因此对齐 Claude 的阈值不会损失准确性 —— 并结合 size gate，避免小 session 频繁打扰）。</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_LONG_GAP_SECONDS</code></td>
    <td>Copilot session 触发该提醒前的空闲阈值（秒）。默认：<code>0</code>（关闭）。GitHub 官方文档指出 Copilot CLI 没有 inactivity timeout，并且已经原生自动压缩自身 context（使用率约 80-95% 时）—— 这里没有需要提醒的空闲相关风险，因此交由 Copilot 自身机制处理，而不是臆造一个并不存在的 API。如果仍希望针对 Copilot 启用基于空闲时间的提醒，可设置为正数。</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_TEXT_FILE_MAX_BYTES</code></td>
    <td>构建每次运行的前后快照 diff 时，bot 会按文本读取的最大文件大小。默认：<code>200000</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>MAX_TELEGRAM_MESSAGE_LENGTH</code></td>
    <td>应用拆分回复前使用的最大消息长度。默认：<code>3000</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SENSITIVE_DIFF_FILTER</code></td>
    <td>隐藏敏感文件的 diff。默认：<code>true</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SECRET_SCRUB_FILTER</code></td>
    <td>在发送到 Telegram 之前，对 tokens、keys、<code>.env</code> 值、certificates 以及类似秘密输出做脱敏。默认：<code>true</code>（强烈建议开启）。</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_INCLUDE_PATH_GLOBS</code></td>
    <td>强制把匹配的路径包含进 diff。示例：<code>.github/*,.profile.test,.profile.prod</code></td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_EXCLUDE_PATH_GLOBS</code></td>
    <td>在打包默认值之外额外添加 diff 排除规则。示例：<code>.*,personal/*,sensitive*.txt</code> 说明：<code>.*</code> 会匹配隐藏路径，包括隐藏目录中的文件。</td>
  </tr>
</table>


<h3>语音转文字</h3>

<table>
  <tr>
    <td width="332"><code>ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT</code></td>
    <td>默认：<code>false</code>。如果为 <code>true</code>，则启用语音消息和音频文件识别。系统会检查所需的二进制或库依赖，缺失时提示用户安装。</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_MODEL</code></td>
    <td>Whisper STT 使用的模型。默认：<code>base</code><br />可用模型：<code>tiny</code> 约 <code>72 MB</code>、<code>base</code> 约 <code>139 MB</code>、<code>large-v3-turbo</code> 约 <code>1.5 GB</code><br />模型会在你第一次发送语音消息时自动下载。一般使用推荐 <code>base</code>。如果你想要更好的准确率和质量，可以尝试 <code>turbo</code>。</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_TIMEOUT_SECONDS</code></td>
    <td>默认：<code>120</code>。STT 进程的超时时间。通常处理速度已经足够快，但如果你选择 <code>turbo</code>，第一次语音消息可能会因为下载模型而根据网速超过超时限制。</td>
  </tr>
</table>

<h3>状态与日志</h3>

<table>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json</code></td>
    <td>会话状态主文件。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json.bak</code></td>
    <td>状态备份文件。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/logs</code></td>
    <td>日志目录。</td>
  </tr>
</table>

示例：

```env
APP_LOCALE=en
WORKSPACE_ROOT=~/git
TELEGRAM_BOT_TOKENS=bot_token_one
ALLOWED_CHAT_IDS=123456789
DEFAULT_AGENT_PROVIDER=codex
CODEX_BIN=codex
COPILOT_BIN=copilot
CLAUDE_BIN=claude
CODEX_APPROVAL_POLICY=on-request
CODEX_SANDBOX_MODE=workspace-write
CLAUDE_PERMISSION_MODE=bypassPermissions
ENABLE_SENSITIVE_DIFF_FILTER=true
ENABLE_SECRET_SCRUB_FILTER=true
```

## 🧠 会话管理

会话按以下范围区分：

- Telegram bot
- Telegram chat

这意味着同一个 Telegram 账号可以同时使用多个 bot，而不会把会话混在一起。

示例：

- Bot A + 你的 chat -> backend 工作
- Bot B + 你的 chat -> frontend 工作
- Bot C + 你的 chat -> infra 工作

当前活动会话还会绑定到：

- 项目文件夹
- 提供方
- 如果有的话，branch 名称

<details>
<summary><b>每个会话会保存：</b></summary>

- 会话名称
- 项目文件夹
- branch 名称
- 提供方
- timestamps
- 该 bot/chat 范围下的活动会话选择
</details>

### 🔓 工作区并发锁

同一时间，每个**项目文件夹**只能有一个代理运行实例在执行，不管它是由哪个 chat 或 Telegram bot 触发的。

- **项目忙碌中**：该工作区里已经有一个代理运行实例在执行
- **代理忙碌中**：该运行实例仍在处理当前请求

bot 会强制这个限制，避免两个 agent 同时写入同一个 workspace，从而减少冲突修改和数据损坏的风险。

如果同一个 project 已经有 agent 在运行，又收到新的消息，bot 会立即回复：

> ⏳ 项目上已有代理正在运行。请等待其完成。

这个 lock 只保存在内存中，不写入磁盘，所以当 agent 完成、失败或 server 重启时会自动释放。

### Claude 的问题

Claude 使用结构化的 `AskUserQuestion` 请求在 Telegram 中显示选项，支持多个问题和多选。选择答案后点击 **提交答案**，也可以直接输入回复或新问题。输入的文本会立即传给正在等待的 Claude 请求，而不会排在该请求后面。取消会关闭问题；`/abort` 会停止本次运行。请求结束或机器人重启后，按钮将失效。

Claude 的普通文本和编号列表不会生成按钮。Codex 和 Copilot 保留现有的文本识别式快捷回复按钮；这些按钮是可选的，不会阻止用户输入后续问题。

此功能使用 Claude CLI 的双向 `stream-json` 控制协议，与 Agent SDK 使用的协议相同，无需新增 SDK 依赖，也不改变 Python 版本要求。连接握手已在 Claude Code 2.1.284 上验证。请保持 Claude Code 为最新版本。设置 `dontAsk` 或禁止 `AskUserQuestion` 会禁用结构化问题；机器人不会覆盖这些权限设置。

### 💬 排队问题

如果当前 project 已经有一个 代理运行 在执行，后续文本消息不会被拒绝，而是会进入队列。

- 新问题会追加到磁盘上的 queued-questions file
- 当前 agent 会继续处理之前的请求
- 当该 run 正常结束后，bot 会自动开始处理队列中的问题

如果当前 run 被 abort 且仍有 排队问题 在等待，bot 不会自动继续。它会询问你是否继续处理剩余问题，以及是打包处理还是逐个处理。

## ⚠️ Diff（文件变更）

_在每次 代理运行 期间，bot 也会为项目生成轻量的 前后快照，用来汇总改动文件并把 diff 发回 Telegram。这个 快照 由 bot 应用自己生成，而不是由 Codex、Copilot 或 Claude Code 生成。_

**快照说明：**

- app 会在 run 前后扫描 项目目录
- 对于普通文本文件，app 会优先使用本次 run 的 快照 diff，而不是 git head diff
- 常见的 依赖、缓存 和 运行时目录 也会被跳过
- 二进制文件 以及大于 `SNAPSHOT_TEXT_FILE_MAX_BYTES` 的 文件 不会按文本读取
- 对于很大的 project，这次额外扫描可能带来明显的 I/O 和内存开销
- 如果 快照 无法把某个 文件 表示成文本，app 会在可能时 fallback 到 `git diff`
- 对于大文件或非文本文件，diff 仍可能被省略，并替换为一条简短说明

快照排除规则位于套件资源中：

- `src/coding_agent_telegram/resources/snapshot_excluded_dir_names.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_dir_globs.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_file_globs.txt`

你可以在 环境文件 中覆盖这些默认值，而无需修改已安装的套件：

- `SNAPSHOT_INCLUDE_PATH_GLOBS`
  强制把匹配的 path 包含进 diff。
  示例：`.github/*,.profile.test,.profile.prod`

- `SNAPSHOT_EXCLUDE_PATH_GLOBS`
  在 套件 默认值之外增加额外的 diff 排除规则。
  示例：`.*,personal/*,sensitive*.txt`
  说明：`.*` 会匹配隐藏路径，包括隐藏目录中的文件。

如果 include 和 exclude 同时命中，则 include 优先。

## 🌿 Branch 行为

bot 会把 project 和 branch 当成一组信息来处理。

- 选择 project 时不会悄悄切到无关的 branch
- 如果需要 branch 输入，bot 会提示你选择
- 在会话相关消息里显示 branch 信息时，项目和 branch 会一起展示

当你创建或切换 branch 时，bot 会明确引导你选择 source：

- <code>local/&lt;branch&gt;</code> 表示使用本地 branch 作为 source
- <code>origin/&lt;branch&gt;</code> 表示先从远端 branch 更新，再切换

如果 bot 发现会话里保存的 branch 与当前仓库 branch 不一致，它不会盲目继续，而是会询问你要使用哪一个 branch：

- 保留会话中保存的 branch
- 保留当前 repository branch

如果你偏好的 source branch 已缺失，bot 会基于 default branch 和 current branch 提供 fallback source，而不是直接把你丢给原始 Git error。

## 🔐 Git trust 行为

- 已存在的 folder 遵循 `CODEX_SKIP_GIT_REPO_CHECK`
- 通过 `/project <name>` 创建的 folder 会被此 app 标记为 trusted
- 通过 `/project <name>` 选择的已有 folder，在你于 Telegram 中确认 trust 之前仍然保持 untrusted
- 因此，新建的项目文件夹可以直接使用
- 可以通过 `ENABLE_COMMIT_COMMAND` 完全禁用 `/commit`
- 会修改内容的 `/commit` 操作只允许在 trusted project 上执行

## 🪵 日志

log 会**同时写入 stdout 和轮转日志文件**，路径为：

- `~/.coding-agent-telegram/logs`（10 MB 轮转，保留 3 份备份）

> **注意：**如果你同时盯着 terminal 又去 tail 日志文件，每条消息都会出现两次。这是正常行为。请二选一查看，不要同时看两边。

<details>
<summary><b>常见记录事件</b></summary>

- bot 启动与 polling 启动
- project 选择
- 会话创建
- 会话切换
- 活动会话报告
- 正常 run 执行（包含截断后的 prompt 审计日志行）
- resume 失败后的会话替换
- warnings 与 runtime errors
</details>

## 🗂️ 项目结构

- `src/coding_agent_telegram/`
  应用主代码

- `tests/`
  测试套件

- `startup.sh`
  本地启动与运行入口

- `src/coding_agent_telegram/resources/.env.example`
  标准环境模板，同时用于仓库启动和套件安装

- `pyproject.toml`
  打包 与依赖配置

## 📦 发布版本规则

套件版本由 Git tags 推导而来。

- TestPyPI/testing: `v2026.3.26.dev1`
- PyPI prerelease: `v2026.3.26rc1`
- PyPI stable: `v2026.3.26`

## ❓ 常见问题 / 故障排查

<details>
<summary><b>为什么 Codex 无法从 Telegram 创建 branch、commit 或运行 Gradle/SwiftPM，而我在终端里的 <code>codex</code> 却可以？</b></summary>

因为本应用以固定的策略运行 Codex，即使 sandbox 本身相同，实际效果也比你的终端更严格。

每次运行 Codex 时，本应用都会传入 `-c approval_policy=$CODEX_APPROVAL_POLICY -c sandbox_mode=$CODEX_SANDBOX_MODE`，这会**覆盖** `~/.codex/config.toml` 中的任何设置。默认值为 `on-request` 和 `workspace-write`。

**`workspace-write` 允许做什么**

| | 是否允许？ |
|---|---|
| 读取任意文件 | 是 |
| 在项目文件夹、`/tmp`、`$TMPDIR` 内写入 | 是 |
| 写入项目中的 `.git`（创建 branch、commit、`git worktree add`） | **否**，`.git` 是只读的 |
| 写入项目中的 `.codex`、`.agents` | 否 |
| 写入你 home 目录下的任何位置（例如 `~/.gradle`、`~/Library/Caches`、`~/.cache`、`~/.pyenv/shims`） | 否 |
| 网络访问，包括本地 socket | 否 |

**`never` 是什么意思**

`never` **并不是**“永远不会被阻止”的意思。它表示 Codex 永远不被允许*请求*超出 sandbox 所给予的权限。因此每个被阻止的操作都会立即失败。Codex session 中的典型症状：

- Codex 表示它对 `.git` 只有只读权限，无法创建 branch 或 commit
- Gradle：`Could not create service of type FileLockContentionHandler … java.net.SocketException: Operation not permitted`
- SwiftPM：`… is not accessible or not writable, disabling user-level cache features`，随后出现 `unable to open output file '~/.cache/clang/ModuleCache/…'`
- `pyenv: cannot rehash: ~/.pyenv/shims isn't writable`

**为什么你的终端不会遇到这个问题**

交互式 `codex` session 通常也运行在相同的 `workspace-write` sandbox 中，但使用的是 `approval_policy=on-request`。当某个命令需要更多权限（写入 `.git`、下载、使用项目之外的 cache）时，Codex 会带着提权请求重新运行它。如果你的 `~/.codex/config.toml` 设置了自动 reviewer，例如 `approvals_reviewer = "guardian_subagent"`，该 reviewer 会批准或拒绝请求，你根本看不到任何提示。所以终端*确实*会超出 sandbox，只是悄无声息地进行。在 `never` 下，这条路径并不存在。在默认的 `on-request` 下，这条路径存在，但仅当配置了 reviewer 时才可用。

**如何选择设置**

| `CODEX_APPROVAL_POLICY` + `CODEX_SANDBOX_MODE` | Telegram 中的提示 | 能否超出 sandbox？ |
|---|---|---|
| `never` + `workspace-write` | 无 | 否。被阻止的操作会失败。 |
| `on-request` + `workspace-write`（默认） | 无（本应用不会转发提示） | 仅当你的 Codex 配置中有会批准该请求的 `approvals_reviewer` 时才可以。如果没有，就没有任何东西能批准它，因此应视为不会获批。 |
| `never` + `danger-full-access` | 无 | 完全没有 sandbox。Codex 可以做你的用户账户能做的任何事情。 |

`on-request`（默认）给予 Codex 的权限范围比 `never` *更大*，而不是更小：同样的 sandbox，外加一条在 reviewer 同意时突破 sandbox 的途径。如果你希望被阻止的操作立即失败、绝不请求提权，请选择 `never`。如果你希望 bot 的行为与终端一致，并且你在终端中已经依赖自动 reviewer，请保留 `on-request`。只有对你完全信任的项目和 prompt 才选择 `danger-full-access`。

**检查 session 中发生了什么**

Codex session 日志位于 `~/.codex/sessions/YYYY/MM/DD/rollout-*-<session-id>.jsonl`。在文件中搜索 `Operation not permitted` 或 `not writable` 可以找到被 sandbox 拒绝的操作，搜索 `require_escalated` 可以找到提权请求。`turn_context` 条目会显示某个回合实际使用的 `approval_policy` 和 sandbox。
</details>

<details>
<summary><b>为什么在普通终端里运行 <code>claude --resume</code> 看不到从 Telegram 创建的 session？</b></summary>

这是 Claude Code CLI 的预期行为，不是本应用的 bug。

本 bot 创建的 session 是通过 Claude Code 的 headless `-p`/print 模式运行的。Claude Code 会在 transcript 中把这样启动的 session 标记为 `entrypoint: "sdk-cli"`，而你直接在终端输入 `claude` 启动的 session 则是 `entrypoint: "cli"`。不带 session ID 的交互式 `claude --resume` 选择器只会列出 `entrypoint` 为 `cli` 的 session —— 它有意隐藏 headless/由 SDK 驱动的运行，把它们当作自动化输出而非需要手动接续的对话。

session 数据本身并没有丢失或不同——它是一个完全正常、可以完整恢复的 Claude Code session，保存在 `~/.claude/projects/<encoded-project-path>/<session-id>.jsonl` 下。只要拿到 ID，就可以直接恢复：

```bash
claude --resume <session-id>
```

这正是本应用要自带一套 session 发现机制（供 `/switch` 使用）而不是依赖原生选择器的原因——它直接扫描 JSONL 文件，并按项目路径匹配，所以即便在普通的 `claude --resume` 中永远不会出现，Telegram 创建的 session 依然会在这里显示出来。

Codex 和 Copilot 自身的 resume/list 命令并不做这种交互式与 headless 的区分，这就是为什么这两个 provider 的 session 在普通终端里依旧能正常显示。
</details>

<details>
<summary><b>这个应用会比直接使用 Claude Code 终端消耗更多 token 吗？</b></summary>

不是因为每次调用本身存在固有的额外开销差异——headless（`-p`）和交互式 Claude Code 使用的是相同的底层协议和计费方式。但在实际使用中，24/7 的 Telegram 使用方式确实可能比典型的终端使用消耗明显更多 token，原因有两个会相互叠加：

- **session 可能无限增长。** 由于 bot 会很方便地在数小时甚至数天内持续恢复同一个 session，如果你从不轮换它，一个 session 可能会累积数百个回合和数兆字节的 transcript。而在交互式终端中，你更自然的做法是完成一个任务后下次重新开始，context 因此更容易保持较小。
- **Telegram 消息之间的空闲间隔会让 prompt cache 过期。** Claude 的 prompt cache TTL 很短。如果你在这个窗口内回复，后续回合就是便宜的 cache read。如果间隔很长（比如你睡了一觉第二天早上才回复），下一条消息就必须把*全部*已累积的 context 作为代价高得多的 cache write 从头重新处理——而且这个成本会随着 session 当时已有的大小而增长。这就是为什么即便还没到"高峰"时段，你当天发出第一条消息时用量也可能骤增。

**缓解方法：** 对长期使用的 session 定期运行 `/compact`（本应用已支持作为 Telegram 命令），而不是让一个 session 无限期运行下去，尤其是当你发现它已经空闲了很长时间时。为不相关的工作开一个新的 `/new` session，也有助于把 context——以及成本——控制在合理范围内。

现在应用也会自动执行这一步，通过结合每个 provider 的两个信号，只在确实可能有影响时才打断你：一个空闲时间阈值（`CLAUDE_LONG_GAP_SECONDS` / `CODEX_LONG_GAP_SECONDS` / `COPILOT_LONG_GAP_SECONDS`），*以及* session 已经积累了多少 context（对于小型、成本低的 session，即便已经空闲了一段时间，也会跳过提醒，因为从头重新处理它们的代价可以忽略不计）。默认值：Claude Code 和 Codex 均为 1 小时 —— Claude 的数字背后有真实证据支撑（见上文），虽然 OpenAI 并未为 Codex 公布相应数字，但 Codex 自身的 cache 通常也比 Claude 更短命，因此对齐 Claude 的阈值不会损失准确性，只会减少打扰次数，尤其是现在还结合了 size gate；而 Copilot 默认关闭，因为[GitHub 官方文档](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management)明确指出 Copilot CLI 完全没有 inactivity timeout，并且已经原生自动压缩自身 context（使用率约 80-95% 时）—— 这里没有任何与空闲相关的问题需要提醒，因此交由 Copilot 自身机制处理，而不是臆造一个。如果仍希望针对 Copilot 启用基于空闲时间的提醒，可将 `COPILOT_LONG_GAP_SECONDS` 设为正数。

当空闲阈值和 size gate 同时满足时，它会先扣住你的消息并询问：

> ⏳ 这个 session 已经空闲了 {gap}。现在恢复很可能会从头重新处理整段对话（provider 的响应 cache 大概率已经过期），可能会比平时多消耗不少 token。compact 同样需要重新处理一次当前上下文来生成摘要，所以如果这个 session 已经很大，也会消耗不少 token。切换到新 session 可以完全跳过这次重新处理，但会失去这段对话的所有记忆。要切换到新 session、先 compact，还是直接继续？
>
> [🆕 切换到新 session]
> [🔄 先 compact]
> [⚠️ 直接继续]

请注意，`/compact` 本身也不能免除这项开销：它的原理是恢复当前（可能已经变冷的）session，让它对自己做总结，因此仍要付出和直接回复一样的一次性全量 transcript 重新处理成本——区别只在于之后只需要付一次，而不是每一轮都付，因为得到的新 session 从很小的规模开始。**切换到新 session** 是唯一能完全避免这次重新处理的选项：它不会恢复旧 session，而是直接放弃其上下文、完全重新开始——代价是彻底失去那部分上下文，而不是把它压缩成摘要。

选择**切换到新 session** 会开启一个全新的空 session，并在其上继续处理你的消息——新 session 会以旧 session 名称加上递增的 `-newN` 后缀命名（例如 `fix-bug` → `fix-bug-new1` → 再次切换后变为 `fix-bug-new2`），这样你在 `/switch` 中依然能与原始 session 区分开来。选择**先 compact** 会先总结当前 session，再基于该摘要开启一个新 session，然后在新 session 上继续处理你的消息——命名方式类似，但改用 `-resumeN` 后缀（例如 `fix-bug` → `fix-bug-resume1` → 下次 compact 时变为 `fix-bug-resume2`）。选择**直接继续**则只会像平时一样在现有 session 上继续。可以用 `LONG_GAP_WARNING_ENABLED=false` 关闭整个检查机制。
</details>

<details>
<summary><b>Claude session 突然报错 "Failed to authenticate: OAuth session expired and could not be refreshed"</b></summary>

即使 `claude auth status` 显示已登录，甚至你刚刚重新登录之后，这个问题依然可能出现。Claude Code 平时使用的交互式 OAuth session，可能会单独在这个 bot 创建 session 所用的 headless、独立子进程方式下失效，而与你实际的登录状态无关——这种情况在 Claude Code CLI 自动更新之后出现过，也可能是间歇性的。

如果用户通过 `/new`、恢复某个 session，或发送任意消息实时遇到了这个问题，bot 会识别出这个特定的失败，并立即回复修复说明，而不是原始的 CLI 报错。

**修复方法**：在运行此 bot 的主机上：

1. 运行 `claude setup-token`，并在打开的浏览器中批准访问。**真正的令牌之后会打印在你的终端里（以 `sk-ant-oat01-` 开头），浏览器里不会显示**——从浏览器页面本身而不是终端复制内容是个常见的错误，那样是不行的。这会创建一个长期有效（约 1 年）的身份验证令牌——这是 Anthropic 官方支持的 headless/自动化用途机制（与 GitHub Actions 所用的相同）。与交互式 OAuth session 不同，它不依赖于从独立后台进程中正常刷新 Keychain/session，因此设置一次后，预计在到期之前都无需再次处理。
2. 复制打印出的令牌，然后根据你运行本应用的方式，用对应的命令保存它——bot 自身的回复会自动选择正确的命令，这里列出以供参考：
   - 通过 `pip` 或一行式 `install.sh` 安装（Quick Start 方案 A/B）：`coding-agent-telegram claude-auth <token>`
   - 从克隆的仓库中用 `./startup.sh` 运行（Quick Start 方案 C）：`./startup.sh claude-auth <token>`

   这两个命令都会把令牌以 `CLAUDE_CODE_OAUTH_TOKEN` 的形式保存到你的 env 文件中，并立即重新验证 Claude 身份验证，因此你会马上知道成功还是失败，而不是盲目重启后干等。
3. 重启 bot，让正在运行的进程应用这一改动。

你也可以跳过该命令，直接在你的 env 文件（`.env_coding_agent_telegram`）里自行设置 `CLAUDE_CODE_OAUTH_TOKEN=<token>`——上面两个命令只是对这一操作的便捷封装，外加自动验证。
</details>

## 📌 说明

- 本项目面向在自己机器上本地运行 agent 的用户。
- Telegram bot 是控制界面，不是实际执行环境。
- 如果你运行多个 bot，也可以由同一个 server process 统一管理。
