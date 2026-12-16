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
  <p><strong>輕量、多 Bot、多工作階段、多工、24/7 AI Coding Agent</strong></p>
  <p>透過 Telegram 隨時隨地控制你本機的 AI Coding Agent。</p>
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

   ## ✨ 為什麼使用它
  - ✅ 輕量：沒有重型框架，行為清楚透明
  - ✅ 多 Bot：支援多個聊天、多個工作階段
  - ✅ 使用 Telegram 控制 Codex / Copilot / Claude Code CLI
  - ✅ 可以在 code block 中輕鬆檢視 agent 回覆與改動檔案
  - ✅ agent 執行期間也能把後續問題排入佇列
  - ✅ 支援 ✏️ 文字、🌄 圖片和 🎙️ 語音訊息

   ## 🔁 裝置與工作階段無縫切換

  你可以先在 Telegram 開始一個工作階段，之後在電腦上繼續同一個 Codex/Copilot/Claude Code CLI 工作階段，不需要額外折騰。使用 `/switch` 也能在 Telegram 與 command line 之間自然切換。
  
  - 使用 `/switch` 繼續本機工作階段
  - 也支援歷史工作階段

   ## 🛠️ 典型本機流程
   ```bash
   coding-agent-telegram # 或執行 ./startup.sh
   ```

   ##### 在 Telegram：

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

→ 一行指令安裝： 
```
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

<table>
   <tr>
   <td width="65%" valign="top">

   ## 🔐 安全性

- 透過 `ALLOWED_CHAT_IDS` 對私人聊天進行白名單控制
- 每個 project 同一時間只允許一個活躍 agent，以降低衝突寫入
- 敏感檔案 diff 會被隱藏
- API keys、tokens、`.env` 值、certificates、SSH keys 與類似秘密輸出在送回 Telegram 前都會被遮罩
- 執行期 app 資料保存在 `~/.coding-agent-telegram` 之下
- 現有資料夾在執行會修改內容的 Git operation 前，可能需要先確認 trust
- 伺服器不會進行隱藏的外部呼叫，一切都由你掌控。
- 預設在 Codex 的 sandbox 內執行（`workspace-write`），因此你不需要授予 `danger-full-access`。sandbox 會封鎖對 `.git` 的寫入、網路存取以及在專案以外的寫入；這代表什麼以及如何調整，請參閱常見問題
- Claude Code 整合支援可設定的 permission modes 以及 tool allow/deny lists
   </td>
   <td width="35%" valign="top">

   ## ✅ 執行需求

啟動 server 前，請先準備：

- Python 3.9 或以上
- 由 _@BotFather_ 建立的 Telegram bot token
- 你的 Telegram chat ID
- 已在本機安裝 Codex CLI 及/或 Copilot CLI 及/或 Claude Code CLI
- [安裝 Codex CLI](https://developers.openai.com/codex/cli)
- [安裝 Copilot CLI](https://github.com/features/copilot/cli)
- [安裝 Claude Code CLI](https://code.claude.com/docs/en/quickstart)
- [可選] Whisper、ffmpeg
   </td>
   </tr>
</table>

## 🦞 如果我已經有 Openclaw，為什麼還需要它？
Openclaw 提供非常完整的能力，也內建了名為 Pi-Agent 的 agent loop，適合更多元的 use case。我自己也很喜歡 Openclaw，過去也曾用它來寫 code。不過對純 coding 來說，它未必永遠是最佳選擇，因為內建的大型 system prompt 和額外 context 有時會讓模型更容易分心。Claude Code / Codex / Copilot 在 coding 場景下通常仍然更有效率、更準確、更不容易跑偏，也更直接。這個 project 刻意保持簡單，只整合 Codex / Copilot / Claude Code CLI，所以你其實是在直接把工作交給 Codex / Copilot / Claude Code。

## 🆚 如果我已經有 Claude Code + Telegram Plugin，為什麼還需要它？

| 功能 | Claude Code + 官方 Telegram Plugin | coding-agent-telegram（支援 Claude） |
|------|------------------------------------|--------------------------------------|
| 透過 Telegram 與 AI 對話 | ✅ | ✅ |
| 編輯本機程式碼並執行指令 | ✅ | ✅ |
| 需要預先啟動一個 CLI 工作階段 | **是** | **否**（自動啟動或恢復工作階段） |
| 支援多個 AI 提供商 | ❌ 僅支援 Claude | ✅ Claude Code、Codex CLI、GitHub Copilot CLI |
| 透過 Telegram 管理專案 | ❌ | ✅ `/project` |
| 透過 Telegram 管理分支 | 手動執行 Git 指令 | ✅ `/branch` 工作流程 |
| 建立與切換工作階段 | 僅限目前啟用的 Claude 工作階段 | ✅ `/new`、`/switch`、`/current`、`/compact` |
| 恢復既有的本機 CLI 工作階段 | ❌ | ✅ |
| 跨裝置延續同一個工作階段 | 有限制 | ✅ |
| 防止多個 Agent 同時修改同一個工作區 | ❌ | ✅ 防止多個 Agent 同時修改同一個專案 |
| Agent 忙碌時的工作佇列 | ❌ | ✅ |
| 獨立的檔案系統快照與 Diff | ❌ | ✅ |
| 在 Telegram 中檢視結構化檔案 Diff | ❌ | ✅ |
| Secret 與敏感 Diff 過濾 | ❌ | ✅ |
| 內建 Git 工作流程（pull / push / commit） | 手動操作 | ✅ |
| 支援多個 Bot | 需要執行多個實例 | ✅ 由單一伺服器統一管理 |
| 專案層級狀態管理 | ❌ | ✅ |
| 與 AI 提供商無關的架構 | ❌ | ✅ |

> **核心差異**
>
> 官方 Claude Code Telegram Plugin 會將 Telegram 連接到**一個已經執行中的 Claude Code 工作階段**。
>
> **coding-agent-telegram** 則充當一個 **Telegram Control Plane（控制平面）**，透過單一介面管理專案、分支、工作階段、Git 工作流程，以及多個 Coding Agent（Claude Code、Codex CLI、GitHub Copilot CLI）。

### 🏛️ 架構

#### Claude Code + Telegram Plugin

```text
Telegram
    │
    ▼
Claude Code Channel
    │
    ▼
一個正在執行中的 Claude Code 工作階段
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
專案 • 分支 • 工作階段 • 佇列 • Git • Diff • Secret 過濾
```

## 🚀 快速開始

### 方案 A：一行啟動腳本
```bash
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

### 方案 B：使用 `pip` 從 PyPI 安裝
```bash
pip install coding-agent-telegram
coding-agent-telegram
```

已安裝的 `coding-agent-telegram` 指令包含與 `./startup.sh` 相同的輪詢 watchdog：bot crash 或 Telegram heartbeat 過期後會自動重新啟動；DNS 或網路不可用時會採用 backoff 策略重試。

### 方案 C：從 clone 下來的 repository 執行
```bash
git clone https://github.com/daocha/coding-agent-telegram
cd coding-agent-telegram
./startup.sh
```

### 🌐 啟動 Bot Server
##### 第一次執行時，app 會建立 env 檔案，並告訴你需要填寫哪些欄位。
##### 更新 env 檔案後，再次執行：
```bash
# 如果你使用方案 A 或方案 B，則執行
coding-agent-telegram

# 如果你使用方案 C，則再次執行此指令
./startup.sh
```

## 🎙️ [可選] 語音轉文字功能：準備本機 OpenAI-Whisper 依賴

這部分可選啟用 Telegram 語音訊息的本機 Whisper 語音轉文字功能。音訊檔案最大限制為 `20 MB`。

```bash
# 如果你是用 pip 安裝
coding-agent-telegram-stt-install

# 如果你是從 clone 的 repository 執行
./install-stt.sh
```

建議的 env 設定：

```text
ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true
OPENAI_WHISPER_MODEL=base
OPENAI_WHISPER_TIMEOUT_SECONDS=120
```

說明：

- Whisper 會在首次使用時自動把所選模型下載到 `~/.cache/whisper`。
- 如果你選擇 `OPENAI_WHISPER_MODEL=turbo`，第一次語音轉錄更容易在 `large-v3-turbo.pt` 尚在下載時觸發逾時。
- 語音訊息轉錄完成後，bot 會先把辨識出的文字回傳到 Telegram，再把它交給 agent。這樣更方便排查辨識錯誤。

## 🔑 Telegram 設定

### 取得 Bot Token

1. 開啟 Telegram，並與 `@BotFather` 開始聊天。
2. 傳送 `/newbot`。
3. 依提示設定：
   - 顯示名稱
   - 以 `bot` 結尾的 bot 使用者名稱
4. BotFather 會回傳 HTTP API token。
5. 把這個 token 填入 `~/.coding-agent-telegram/.env_coding_agent_telegram` 中的 `TELEGRAM_BOT_TOKENS`。

### 取得 Chat ID

最可靠的方式是使用你自己的 bot token 呼叫 Telegram 的 `getUpdates` API。

1. 與你的 bot 開始聊天，並傳送一則訊息，例如 `/start`。
2. 在瀏覽器開啟以下 URL，並將 `<BOT_TOKEN>` 替換掉：

```text
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

3. 在 JSON 回應中找出 `chat` 物件。
4. 複製其中數值型的 `id` 欄位。
5. 把該值填入 `~/.coding-agent-telegram/.env_coding_agent_telegram` 中的 `ALLOWED_CHAT_IDS`。

說明：

- 私人聊天的 chat ID 通常是正整數。
- 如果 `getUpdates` 回傳空結果，請先再傳一則訊息給 bot，然後重試。

## 📨 支援的訊息類型

bot 目前接受：

- 文字訊息
- 圖片
- 當 `ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true` 且已安裝本機 Whisper 依賴時的語音訊息與音訊檔案
- Codex 與 Claude Code 工作階段支援文字與圖片；Copilot 工作階段目前僅支援文字。所有提供者皆不支援影片

## 🤖 Telegram 指令

<table>
  <tr>
    <td width="332"><code>/start [session_name]</code></td>
    <td>從頭開始一個全新任務。機器人會先詢問工作階段名稱（選擇<b>使用自訂工作階段名稱</b>後輸入名稱，或選擇<b>使用預設工作階段名稱</b>），接著依序引導你選擇提供者、專案和分支，最後建立新工作階段。專案按鈕會分頁列出 <code>WORKSPACE_ROOT</code> 底下第一層的非隱藏子資料夾。若直接帶上 <code>session_name</code>，則略過名稱詢問。</td>
  </tr>
  <tr>
    <td width="332"><code>/provider</code></td>
    <td>為新的工作階段選擇提供者。這個選擇會依 bot 與 chat 儲存，直到你手動修改。</td>
  </tr>
  <tr>
    <td><code>/model</code></td>
    <td>從目前提供者的模型列表中，為使用中工作階段選擇模型。此選擇會儲存在該工作階段的 <code>state.json</code> 中，並在每次恢復該工作階段時套用。建立新工作階段（<code>/new</code>、切換到全新工作階段的 <code>/switch</code>，或 <code>/compact</code>）一律會重設為提供者設定的預設模型。</td>
  </tr>
  <tr>
    <td><code>/model &lt;model_id&gt;</code></td>
    <td>設定不在精選列表中的特定模型 ID。如果它還不是已知選項，bot 會先以一次可拋棄的唯讀呼叫探測 CLI，確認該 ID 確實會被接受後才會儲存——如果 CLI 拒絕該 ID，錯誤訊息會回傳到 chat，且不會儲存任何內容。</td>
  </tr>
  <tr>
    <td width="332"><code>/project &lt;project_folder&gt;</code></td>
    <td>設定目前的 project 資料夾。如果資料夾不存在，app 會建立並標記為 trusted；如果已存在但仍是 untrusted，app 會明確要求確認 trust。</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;new_branch&gt;</code></td>
    <td>為目前的 project 準備或切換 branch。如果 branch 已存在，bot 會把它視為 source candidate；否則會使用 repository 的 default branch 作為 source candidate。</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;origin_branch&gt; &lt;new_branch&gt;</code></td>
    <td>使用 <code>&lt;origin_branch&gt;</code> 作為 source candidate 來準備或切換 branch。無論哪種形式，bot 之後只會提供實際存在的 source choices：<code>local/&lt;branch&gt;</code> 和 <code>origin/&lt;branch&gt;</code>。若只存在其中一個，就只顯示那個；若兩個都不存在，bot 會提示缺少 branch source。</td>
  </tr>
  <tr>
    <td width="332"><code>/current</code></td>
    <td>顯示目前 bot 與 chat 的作用中工作階段。</td>
  </tr>
  <tr>
    <td><code>/status</code></td>
    <td>顯示各 provider 的配額使用情況：5小時與每週使用率百分比，以及重置時間。絕不會產生付費 API 呼叫：Codex 一律是免費的本機查詢，Claude 的數據也只會重複使用你最近一次透過 bot 產生的真實 Claude 使用紀錄，顯示為「最近一次觀測於 X 前」（僅適用於透過 OAuth 登入的 Pro/Max 帳戶）。兩個視窗分別獨立追蹤：如果其中一個已經過了重置時間（或從未被觀測到），即使另一個視窗仍有最新數據，它也會顯示為 N/A，直到你下一次使用 Claude 時才會更新。Copilot 沒有支援此功能的 API，因此會顯示為不可用。</td>
  </tr>
  <tr>
    <td width="332"><code>/new [session_name]</code></td>
    <td>為目前的專案建立新的工作階段。如果省略名稱，bot 會使用真實工作階段 ID。若缺少提供者、專案或 branch，bot 會引導你完成缺少的步驟。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch</code></td>
    <td>顯示最新的工作階段，依新到舊排序。列表同時包含 bot 管理的工作階段與目前專案的本機 Codex/Copilot/Claude Code CLI 工作階段。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch page &lt;number&gt;</code></td>
    <td>顯示已儲存工作階段的其他頁面。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch &lt;session_id&gt;</code></td>
    <td>透過 ID 切換到指定工作階段。如果你選擇本機 CLI 工作階段，bot 會把它匯入狀態並從那裡繼續。</td>
  </tr>
  <tr>
    <td width="332"><code>/compact</code></td>
    <td>從目前使用中的工作階段建立新的壓縮工作階段，並切換到該工作階段。</td>
  </tr>
  <tr>
    <td width="332"><code>/commit &lt;git commands&gt;</code></td>
    <td>在作用中工作階段的專案內執行已驗證的 <code>git commit</code> 相關指令。僅在 <code>ENABLE_COMMIT_COMMAND=true</code> 時可用。會修改內容的 Git 指令要求專案已 trusted。</td>
  </tr>
  <tr>
    <td width="332"><code>/diff</code></td>
    <td>顯示作用中工作階段專案內已變更的檔案名稱，並分開列出已追蹤與未追蹤檔案。已追蹤檔案會附帶 inline 按鈕，可直接開啟單一檔案的 diff。</td>
  </tr>
  <tr>
    <td width="332"><code>/pull</code></td>
    <td>確認後，透過 Git 從 <code>origin</code> 拉取作用中工作階段目前的分支。適用時，bot 也會一併重新整理預設分支。</td>
  </tr>
  <tr>
    <td width="332"><code>/push</code></td>
    <td>為目前作用中工作階段透過 Git push 至 <code>origin &lt;branch&gt;</code>。push 前 bot 會要求確認。</td>
  </tr>
  <tr>
    <td width="332"><code>/log</code></td>
    <td>顯示作用中工作階段專案最近的五個 Git 提交。</td>
  </tr>
  <tr>
    <td width="332"><code>/reset</code></td>
    <td>選擇 local 或 <code>origin</code> 上的預設／目前分支，然後確認執行 <code>git reset --hard</code>。遠端目標會先被拉取。</td>
  </tr>
  <tr>
    <td width="332"><code>/abort</code></td>
    <td>中止目前 project 的 代理執行。如果還有 排隊問題 在等待，bot 會詢問是否繼續處理。</td>
  </tr>
</table>

<h2>⚙️ 環境變數</h2>

<h3>主要 env 檔案路徑：</h3>

<table>
  <tr>
    <td><code>CODING_AGENT_TELEGRAM_ENV_FILE</code></td>
    <td>如果你希望 app 使用指定的 env 檔案，可設定此項。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/.env_coding_agent_telegram</code></td>
    <td>預設的 env 檔案位置。</td>
  </tr>
  <tr>
    <td><code>./.env_coding_agent_telegram</code></td>
    <td>只有當這個本機檔案已存在時才會使用。</td>
  </tr>
</table>

<h3>必要</h3>

<table>
  <tr>
    <td width="332"><code>WORKSPACE_ROOT</code></td>
    <td>包含你各個 project 目錄的父資料夾。</td>
  </tr>
  <tr>
    <td width="332"><code>TELEGRAM_BOT_TOKENS</code></td>
    <td>以逗號分隔的 Telegram bot token。</td>
  </tr>
  <tr>
    <td width="332"><code>ALLOWED_CHAT_IDS</code></td>
    <td>允許使用此 bot 的 Telegram 私人 chat ID，使用逗號分隔。</td>
  </tr>
</table>

<h3>常用設定</h3>

<table>
  <tr>
    <td width="332"><code>APP_LOCALE</code></td>
    <td>共用 bot 訊息與指令說明所使用的 UI 語言。支援值：<code>en</code>、<code>de</code>、<code>fr</code>、<code>ja</code>、<code>ko</code>、<code>nl</code>、<code>th</code>、<code>vi</code>、<code>zh-CN</code>、<code>zh-HK</code>、<code>zh-TW</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>DEFAULT_AGENT_PROVIDER</code></td>
    <td>新工作階段預設使用的提供者：<code>codex</code>、<code>copilot</code> 或 <code>claude</code>。預設：<code>codex</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_BIN</code></td>
    <td>用來啟動 Codex CLI 的指令。應用程式會在初始化 <code>.env_coding_agent_telegram</code> 時嘗試自動偵測本機安裝的 Codex 路徑。您也可以使用 <code>which codex</code> 查看該路徑。</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_BIN</code></td>
    <td>用來啟動 Copilot CLI 的指令。應用程式會在初始化 <code>.env_coding_agent_telegram</code> 時嘗試自動偵測本機安裝的 Copilot 路徑。您也可以使用 <code>which copilot</code> 查看該路徑。</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_BIN</code></td>
    <td>用來啟動 Claude Code CLI 的指令。應用程式會在初始化 <code>.env_coding_agent_telegram</code> 時嘗試自動偵測本機安裝的 Claude 路徑。您也可以使用 <code>which claude</code> 查看該路徑。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL</code></td>
    <td>可選的 Codex model override。留空則使用 Codex CLI 預設 model。例子：<code>gpt-5.4</code> <a href="https://developers.openai.com/codex/models" target="_blank">OpenAI Codex/OpenAI models</a></td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL</code></td>
    <td>可選的 Copilot model override。留空則使用 Copilot CLI 預設 model。例子：<code>gpt-5.4</code>、<code>claude-sonnet-4.6</code> <a href="https://docs.github.com/en/copilot/reference/ai-models/supported-models" target="_blank">GitHub Copilot supported models</a></td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_MODEL</code></td>
    <td>可選的 Claude Code model override。留空則使用 Claude Code CLI 預設 model。例子：<code>sonnet</code>、<code>opus</code>、<code>haiku</code> <a href="https://code.claude.com/docs/en/model-config" target="_blank">Claude Code model configuration</a></td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL_CHOICES</code></td>
    <td>以逗號分隔的 model 列表，供 Codex 的 <code>/model</code> 指令選用。未設定時，會使用隨附 <code>.env.example</code> 中的值。</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL_CHOICES</code></td>
    <td>以逗號分隔的 model 列表，供 Copilot 的 <code>/model</code> 指令選用。未設定時，會使用隨附 <code>.env.example</code> 中的值。</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_MODEL_CHOICES</code></td>
    <td>以逗號分隔的 model 列表，供 Claude Code 的 <code>/model</code> 指令選用。未設定時，會使用隨附 <code>.env.example</code> 中的值；若範本無法使用，則使用 <code>sonnet,opus,fable,haiku</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_APPROVAL_POLICY</code></td>
    <td>每次執行時傳遞給 Codex 的 approval policy（<code>-c approval_policy=…</code>），會覆寫 <code>~/.codex/config.toml</code> 中的設定。預設：<code>on-request</code>，讓 Codex 可以請求超出 sandbox 的提權（escalation），再由你 Codex 設定中的 <code>approvals_reviewer</code> 決定是否批准；這個 app 永遠不會把核准提示轉發到 Telegram。如果沒有設定 reviewer，就沒有任何主體可以批准請求，被封鎖的操作仍會失敗。<code>never</code> 代表 Codex 永遠不會<i>請求</i>超出 sandbox 的權限，因此任何被 sandbox 封鎖的操作都會立即失敗。這兩個值都<b>不會</b>解除任何 sandbox 限制。請參閱常見問題中的<i>「為什麼 Codex 無法建立 branch……」</i>。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SANDBOX_MODE</code></td>
    <td>每次執行時傳遞給 Codex 的 sandbox mode（<code>-c sandbox_mode=…</code>），會覆寫 <code>~/.codex/config.toml</code> 中的設定。可選值：<code>read-only</code>、<code>workspace-write</code>、<code>danger-full-access</code>。預設：<code>workspace-write</code>：只允許在專案資料夾及暫存資料夾內寫入；<code>.git</code> 維持唯讀，網路存取關閉。建立新 session 時一律以 <code>read-only</code> 執行，不受此設定影響。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SKIP_GIT_REPO_CHECK</code></td>
    <td>如果啟用，會永遠略過 Codex 的 trusted-repo 檢查。</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_PERMISSION_MODE</code></td>
    <td>傳遞給 Claude Code 的 permission mode。可選值：<code>default</code>、<code>acceptEdits</code>、<code>plan</code>、<code>auto</code>、<code>dontAsk</code>、<code>bypassPermissions</code>、<code>manual</code>。預設：<code>bypassPermissions</code>（完全自動化，因為沒有互動式終端機可以核准提示）。</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_ALLOWED_TOOLS</code></td>
    <td>以逗號分隔的 Claude Code tool allowlist，使用 Claude Code 的 permission rule 語法。例子：<code>Read,Edit,Bash(git *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_DISALLOWED_TOOLS</code></td>
    <td>以逗號分隔的 Claude Code tool denylist。例子：<code>Bash(rm *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_COMMIT_COMMAND</code></td>
    <td>啟用 Telegram 的 <code>/commit</code> 指令。預設：<code>false</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>AGENT_HARD_TIMEOUT_SECONDS</code></td>
    <td>單次 代理執行 的硬性 timeout。預設：<code>0</code>（停用）。</td>
  </tr>
  <tr>
    <td width="332"><code>LONG_GAP_WARNING_ENABLED</code></td>
    <td>在恢復一個已經閒置一段時間<em>並且</em>已累積足夠 context（重新處理成本較高）的 session 之前，提醒使用者 provider 的 prompt cache 很可能已經過期 —— 並提供按鈕讓你選擇先 compact 或直接繼續。預設：<code>true</code>。詳見下方 FAQ。</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_LONG_GAP_SECONDS</code></td>
    <td>Claude Code session 觸發此警告前的閒置門檻（秒）。預設：<code>3600</code>（1 小時，對應 Claude Code 的延伸 prompt-cache 保留時間）。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_LONG_GAP_SECONDS</code></td>
    <td>Codex session 觸發此警告前的閒置門檻（秒）。預設：<code>3600</code>（1 小時，與 Claude 相同；OpenAI 並未為 Codex 公布以閒置時間為基礎的 cache 失效數字，而且 Codex 本身的 cache 通常也比 Claude 更短命，因此對齊 Claude 的門檻不會損失準確度 —— 並結合 size gate，避免小型 session 頻繁打擾）。</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_LONG_GAP_SECONDS</code></td>
    <td>Copilot session 觸發此警告前的閒置門檻（秒）。預設：<code>0</code>（停用）。GitHub 官方文件指出 Copilot CLI 沒有 inactivity timeout，並且已經原生自動壓縮自身 context（使用率約 80-95% 時）—— 這裡沒有需要提醒的閒置相關風險，因此交由 Copilot 自身機制處理，而不是自行假設一個並不存在的 API。若仍希望針對 Copilot 啟用以閒置時間為基礎的提醒，可設為正數。</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_TEXT_FILE_MAX_BYTES</code></td>
    <td>建立每次執行的前後 快照 diff 時，bot 會以文字讀取的最大檔案大小。預設：<code>200000</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>MAX_TELEGRAM_MESSAGE_LENGTH</code></td>
    <td>app 分割回覆前使用的最大訊息長度。預設：<code>3000</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SENSITIVE_DIFF_FILTER</code></td>
    <td>隱藏敏感檔案的 diff。預設：<code>true</code>。</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SECRET_SCRUB_FILTER</code></td>
    <td>在送往 Telegram 之前，對 tokens、keys、<code>.env</code> 值、certificates 及類似秘密輸出做遮罩。預設：<code>true</code>（強烈建議啟用）。</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_INCLUDE_PATH_GLOBS</code></td>
    <td>強制把符合條件的 path 納入 diff。例子：<code>.github/*,.profile.test,.profile.prod</code></td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_EXCLUDE_PATH_GLOBS</code></td>
    <td>在套件預設值之外額外加入 diff 排除規則。例子：<code>.*,personal/*,sensitive*.txt</code> 說明：<code>.*</code> 會比對隱藏 path，包括隱藏資料夾內的檔案。</td>
  </tr>
</table>








<h3>語音轉文字</h3>

<table>
  <tr>
    <td width="332"><code>ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT</code></td>
    <td>預設：<code>false</code>。如果為 <code>true</code>，就會啟用語音訊息與音訊檔案識別。系統會檢查所需的 binary 或 library 依賴，缺少時會提示使用者安裝。</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_MODEL</code></td>
    <td>Whisper STT 使用的模型。預設：<code>base</code><br />可用模型：<code>tiny</code> 約 <code>72 MB</code>、<code>base</code> 約 <code>139 MB</code>、<code>large-v3-turbo</code> 約 <code>1.5 GB</code><br />模型會在你第一次傳送語音訊息時自動下載。建議一般使用選 <code>base</code>。如果你想要更好的準確率與品質，可以嘗試 <code>turbo</code>。</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_TIMEOUT_SECONDS</code></td>
    <td>預設：<code>120</code>。STT 進程的逾時時間。一般來說處理速度已足夠快，但如果你選擇 <code>turbo</code>，首次下載可能會視乎網速而超出逾時限制。</td>
  </tr>
</table>

<h3>狀態與日誌</h3>

<table>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json</code></td>
    <td>工作階段狀態主檔。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json.bak</code></td>
    <td>狀態備份檔。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/logs</code></td>
    <td>日誌目錄。</td>
  </tr>
</table>

範例：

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

## 🧠 工作階段管理

工作階段會依以下範圍分開：

- Telegram bot
- Telegram chat

這表示同一個 Telegram 帳號可以同時使用多個 bot，而不會把工作階段混在一起。

範例：

- Bot A + 你的 chat -> backend 工作
- Bot B + 你的 chat -> frontend 工作
- Bot C + 你的 chat -> infra 工作

目前作用中的工作階段也會綁定到：

- 專案資料夾
- 提供者
- 如果有的話，branch 名稱

<details>
<summary><b>每個工作階段會儲存：</b></summary>

- 工作階段名稱
- 專案資料夾
- branch 名稱
- 提供者
- timestamps
- 該 bot/chat 範圍下的作用中工作階段選擇
</details>

### 🔓 工作區並行鎖定

同一時間，每個**專案資料夾**只能有一個代理執行在運作，不論它是由哪個 chat 或 Telegram bot 觸發。

- **專案忙碌中**：該工作區裡已經有一個代理執行在運作
- **代理忙碌中**：該執行仍在處理目前的請求

bot 會強制這個限制，避免兩個 agent 同時寫入同一個 workspace，從而減少衝突修改與資料損壞的風險。

如果同一個 project 已經有 agent 在運行，又收到新的訊息，bot 會立即回覆：

> ⏳ 專案上已有代理正在執行。請等待其完成。

這個 lock 只保存在記憶體中，不會寫入磁碟，所以當 agent 完成、失敗或 server 重新啟動時會自動釋放。

### Claude 的問題

Claude 使用結構化的 `AskUserQuestion` 請求在 Telegram 中顯示選項，支援多個問題和複選。選擇答案後點擊 **提交答案**，也可以直接輸入回覆或新問題。輸入的文字會立即傳給正在等待的 Claude 請求，而不會排在該請求後面。取消會關閉問題；`/abort` 會停止本次執行。請求結束或機器人重新啟動後，按鈕將失效。

Claude 的一般文字和編號清單不會產生按鈕。Codex 和 Copilot 保留現有的文字辨識式快捷回覆按鈕；這些按鈕是選用的，不會阻止使用者輸入後續問題。

此功能使用 Claude CLI 的雙向 `stream-json` 控制協定，與 Agent SDK 使用的協定相同，無需新增 SDK 相依套件，也不改變 Python 版本需求。連線交握已在 Claude Code 2.1.284 上驗證。請保持 Claude Code 為最新版本。設定 `dontAsk` 或禁止 `AskUserQuestion` 會停用結構化問題；機器人不會覆寫這些權限設定。

### 💬 排隊問題

如果目前的 project 已經有一個 代理執行 在執行，之後的文字訊息不會被拒絕，而是會進入佇列。

- 新問題會追加到磁碟上的 queued-questions file
- 目前的 agent 會繼續處理先前的請求
- 當該 run 正常結束後，bot 會自動開始處理佇列中的問題

如果目前的 run 被 abort，而仍有 排隊問題 在等待，bot 不會自動繼續。它會詢問你是否要繼續處理剩餘問題，以及要分批還是逐個處理。

## ⚠️ Diff（檔案變更）

_在每次 代理執行 期間，bot 也會為 project 產生輕量的 前後快照，用來彙整已變更檔案並把 diff 傳回 Telegram。這個 快照 是由 bot app 自己建立，不是由 Codex、Copilot 或 Claude Code 建立。_

**快照說明：**

- app 會在 run 前後掃描 專案目錄
- 對一般文字檔，app 會優先使用本次 run 的 快照 diff，而不是 git head diff
- 常見的 依賴、快取 與 執行時目錄 也會被略過
- 二進位檔案 以及大於 `SNAPSHOT_TEXT_FILE_MAX_BYTES` 的 檔案 不會以文字方式讀取
- 對非常大的 project，這次額外掃描可能增加明顯的 I/O 與記憶體負擔
- 如果 快照 無法把 檔案 表示為文字，app 會在可行時 fallback 到 `git diff`
- 對大檔案或非文字檔，diff 仍可能被省略，並改用簡短訊息代替

快照排除規則位於套件資源：

- `src/coding_agent_telegram/resources/snapshot_excluded_dir_names.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_dir_globs.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_file_globs.txt`

你可以在 環境檔案 中覆蓋這些預設值，而不用修改已安裝的套件：

- `SNAPSHOT_INCLUDE_PATH_GLOBS`
  強制把符合的 path 納入 diff。
  範例：`.github/*,.profile.test,.profile.prod`

- `SNAPSHOT_EXCLUDE_PATH_GLOBS`
  在 套件 預設值之外加入額外的 diff 排除規則。
  範例：`.*,personal/*,sensitive*.txt`
  說明：`.*` 會比對 隱藏路徑，包括隱藏目錄內的檔案。

如果 include 和 exclude 同時命中，include 會優先。

## 🌿 Branch 行為

bot 會把 project 和 branch 當成一組資訊來處理。

- 選擇 project 時不會悄悄切到無關 branch
- 如果需要 branch 輸入，bot 會要求你選擇
- 在工作階段相關訊息中顯示 branch 資訊時，專案和 branch 會一起顯示

當你建立或切換 branch 時，bot 會明確引導你選擇 source：

- <code>local/&lt;branch&gt;</code>：使用本地 branch 作為 source
- <code>origin/&lt;branch&gt;</code>：先從遠端 branch 更新，再切換

如果 bot 發現工作階段中儲存的 branch 與目前儲存庫 branch 不一致，它不會盲目繼續，而會詢問你想使用哪個 branch：

- 保留工作階段中儲存的 branch
- 保留目前 repository branch

如果你偏好的 source branch 已不存在，bot 會根據 default branch 和 current branch 提供 fallback source，而不是直接丟出原始 Git error。

## 🔐 Git trust 行為

- 已存在的 folder 會遵循 `CODEX_SKIP_GIT_REPO_CHECK`
- 透過 `/project <name>` 建立的 folder 會被這個 app 標記為 trusted
- 透過 `/project <name>` 選取的既有 folder，在你於 Telegram 確認 trust 前仍然保持 untrusted
- 因此，新建立的專案資料夾可以立即使用
- 可以用 `ENABLE_COMMIT_COMMAND` 完全停用 `/commit`
- 會修改內容的 `/commit` 操作只允許在 trusted project 上執行

## 🪵 日誌

log 會**同時寫入 stdout 與輪轉 日誌檔案**，路徑如下：

- `~/.coding-agent-telegram/logs`（10 MB 輪轉，保留 3 份備份）

> **注意：**如果你同時看 terminal 又去 tail 日誌檔案，每條訊息都會出現兩次。這是正常行為。請只看其中一邊，不要同時看兩邊。

<details>
<summary><b>常見記錄事件</b></summary>

- bot 啟動與 polling 開始
- project 選擇
- 工作階段建立
- 工作階段切換
- 作用中工作階段報告
- 正常 run 執行（包含被截短的 prompt audit log 行）
- resume 失敗後的工作階段替換
- warnings 與 runtime errors
</details>

## 🗂️ 專案結構

- `src/coding_agent_telegram/`
  app 主程式碼

- `tests/`
  測試套件

- `startup.sh`
  本地啟動與執行入口

- `src/coding_agent_telegram/resources/.env.example`
  標準環境範本，同時用於儲存庫啟動與套件安裝

- `pyproject.toml`
  封裝 與 依賴 設定

## 📦 發行版本規則

套件版本由 Git tags 推導而來。

- TestPyPI/testing: `v2026.3.26.dev1`
- PyPI prerelease: `v2026.3.26rc1`
- PyPI stable: `v2026.3.26`

## ❓ 常見問題 / 疑難排解

<details>
<summary><b>為什麼 Codex 無法從 Telegram 建立 branch、commit 或執行 Gradle/SwiftPM，而我在 terminal 中的 <code>codex</code> 卻可以？</b></summary>

因為這個 app 以固定的策略執行 Codex，即使 sandbox 本身相同，實際上也比你的 terminal 更嚴格。

每次執行 Codex 時，這個 app 都會傳入 `-c approval_policy=$CODEX_APPROVAL_POLICY -c sandbox_mode=$CODEX_SANDBOX_MODE`，這會**覆寫** `~/.codex/config.toml` 中的任何設定。預設值為 `on-request` 與 `workspace-write`。

**`workspace-write` 允許做什麼**

| | 是否允許？ |
|---|---|
| 讀取任何檔案 | 是 |
| 在專案資料夾、`/tmp`、`$TMPDIR` 內寫入 | 是 |
| 寫入專案中的 `.git`（建立 branch、commit、`git worktree add`） | **否**，`.git` 是唯讀的 |
| 寫入專案中的 `.codex`、`.agents` | 否 |
| 寫入你 home 資料夾下的任何位置（例如 `~/.gradle`、`~/Library/Caches`、`~/.cache`、`~/.pyenv/shims`） | 否 |
| 網路存取，包括本機 socket | 否 |

**`never` 是什麼意思**

`never` **並不是**「永遠不會被封鎖」的意思。它代表 Codex 永遠不被允許*請求*超出 sandbox 所給予的權限。因此每個被封鎖的操作都會立即失敗。Codex session 中的典型症狀：

- Codex 表示它對 `.git` 只有唯讀權限，無法建立 branch 或 commit
- Gradle：`Could not create service of type FileLockContentionHandler … java.net.SocketException: Operation not permitted`
- SwiftPM：`… is not accessible or not writable, disabling user-level cache features`，接著出現 `unable to open output file '~/.cache/clang/ModuleCache/…'`
- `pyenv: cannot rehash: ~/.pyenv/shims isn't writable`

**為什麼你的 terminal 不會遇到這個問題**

互動式 `codex` session 通常也在相同的 `workspace-write` sandbox 中執行，但使用的是 `approval_policy=on-request`。當某個指令需要更多權限（寫入 `.git`、下載、使用專案以外的 cache）時，Codex 會帶著提權請求重新執行它。如果你的 `~/.codex/config.toml` 設定了自動 reviewer，例如 `approvals_reviewer = "guardian_subagent"`，該 reviewer 會批准或拒絕請求，你完全不會看到任何提示。所以 terminal *確實*會超出 sandbox，只是靜悄悄地進行。在 `never` 之下，這條路徑並不存在。在預設的 `on-request` 之下，這條路徑存在，但僅在設定了 reviewer 時才可用。

**如何選擇設定**

| `CODEX_APPROVAL_POLICY` + `CODEX_SANDBOX_MODE` | Telegram 中的提示 | 能否超出 sandbox？ |
|---|---|---|
| `never` + `workspace-write` | 無 | 否。被封鎖的操作會失敗。 |
| `on-request` + `workspace-write`（預設） | 無（這個 app 不會轉發提示） | 只有當你的 Codex 設定中有會批准該請求的 `approvals_reviewer` 時才可以。如果沒有，就沒有任何東西能批准它，因此應視為不會獲批准。 |
| `never` + `danger-full-access` | 無 | 完全沒有 sandbox。Codex 可以做你的使用者帳戶能做的任何事情。 |

`on-request`（預設）給予 Codex 的權限範圍比 `never` *更大*，而不是更小：同樣的 sandbox，再加上一條在 reviewer 同意時突破 sandbox 的途徑。如果你希望被封鎖的操作立即失敗、絕不請求提權，請選擇 `never`。如果你希望 bot 的行為與 terminal 一致，而且你在 terminal 中已經仰賴自動 reviewer，請保留 `on-request`。只有對你完全信任的專案與 prompt 才選擇 `danger-full-access`。

**檢查 session 中發生了什麼**

Codex session 日誌位於 `~/.codex/sessions/YYYY/MM/DD/rollout-*-<session-id>.jsonl`。在檔案中搜尋 `Operation not permitted` 或 `not writable` 可以找到被 sandbox 拒絕的操作，搜尋 `require_escalated` 可以找到提權請求。`turn_context` 項目會顯示某個回合實際使用的 `approval_policy` 與 sandbox。
</details>

<details>
<summary><b>為什麼在一般 terminal 執行 <code>claude --resume</code>，看不到從 Telegram 建立的 session？</b></summary>

這是 Claude Code CLI 的預期行為，不是這個 app 的 bug。

這個 bot 建立的 session 是透過 Claude Code 的 headless `-p`/print 模式執行的。Claude Code 會在 transcript 中把這樣啟動的 session 標記為 `entrypoint: "sdk-cli"`，相對於你直接在 terminal 輸入 `claude` 開始的 session 的 `entrypoint: "cli"`。不帶 session ID 的互動式 `claude --resume` 選擇器只會列出 `entrypoint` 為 `cli` 的 session —— 它刻意隱藏 headless／由 SDK 驅動的執行，把這些視為自動化輸出，而不是打算讓人手動接續的對話。

session 資料本身並沒有遺失或不一樣——它是一個完全正常、可以完整恢復的 Claude Code session，儲存在 `~/.claude/projects/<encoded-project-path>/<session-id>.jsonl`。只要拿到 ID，就能直接恢復：

```bash
claude --resume <session-id>
```

這正是為什麼這個 app 要自備一套 session 探索機制（供 `/switch` 使用），而不是仰賴原生選擇器——它會直接掃描 JSONL 檔案，並依 project path 配對，所以即使在一般的 `claude --resume` 中永遠不會出現，Telegram 建立的 session 依然會在這裡顯示出來。

Codex 和 Copilot 在自己的 resume/list 指令中並不會做這種互動式與 headless 的區分，這就是為什麼這兩個 provider 的 session 在一般 terminal 中依舊能正常顯示。
</details>

<details>
<summary><b>這個 app 會比直接使用 Claude Code terminal 消耗更多 token 嗎？</b></summary>

不是因為每次呼叫本身存在固有的額外開銷差異——headless（`-p`）與互動式 Claude Code 使用的是相同的底層協定與計價方式。但實務上，24/7 的 Telegram 使用方式確實可能比一般 terminal 使用方式消耗明顯更多 token，原因有兩個會彼此疊加：

- **session 可能無限膨脹。** 因為 bot 會很方便地在數小時甚至數天內持續恢復同一個 session，如果你從未輪替它，一個 session 可能會累積數百個回合、數 MB 的 transcript。在互動式 terminal 中，你通常會更自然地完成一項任務後、下次重新開始，context 因此比較容易維持較小。
- **Telegram 訊息之間的閒置間隔會讓 prompt cache 過期。** Claude 的 prompt cache TTL 很短。如果你在這個 window 內回覆，後續回合就是便宜的 cache read。如果間隔很長（例如你睡了一覺、隔天早上才回覆），下一則訊息就必須把*全部*已累積的 context 當成貴上許多的 cache write 從頭重新處理一次——而且這個成本會隨著 session 當時已有的大小而增加。這就是為什麼即使還沒到「尖峰」時段，你當天發出第一則訊息時用量也可能暴增。

**緩解方式：** 對長期使用的 session 定期執行 `/compact`（這個 app 已支援作為 Telegram 指令），而不是讓一個 session 無限期地繼續跑下去，尤其是當你發現它已經閒置很久的時候。為不相關的工作另外開一個新的 `/new` session，也有助於把 context——以及成本——控制在合理範圍內。

現在 app 也會自動幫你做這件事，透過結合每個 provider 的兩個訊號，只在真的可能有影響時才打斷你：一個閒置時間門檻（`CLAUDE_LONG_GAP_SECONDS` / `CODEX_LONG_GAP_SECONDS` / `COPILOT_LONG_GAP_SECONDS`），*以及* session 已經累積了多少 context（對於小型、成本低的 session，即使已經閒置一段時間，也會略過提醒，因為從頭重新處理它們的代價可以忽略不計）。預設值：Claude Code 與 Codex 均為 1 小時 —— Claude 的數字背後有實際證據支持（見上文），雖然 OpenAI 並未為 Codex 公布相應數字，但 Codex 本身的 cache 通常也比 Claude 更短命，因此對齊 Claude 的門檻不會損失準確度，只會減少打擾次數，尤其是現在還結合了 size gate；而 Copilot 預設關閉，因為[GitHub 官方文件](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management)明確指出 Copilot CLI 完全沒有 inactivity timeout，並且已經原生自動壓縮自身 context（使用率約 80-95% 時）—— 這裡沒有任何與閒置相關的問題需要提醒，因此交由 Copilot 自身機制處理，而不是自行假設一個。若仍希望針對 Copilot 啟用以閒置時間為基礎的提醒，可將 `COPILOT_LONG_GAP_SECONDS` 設為正數。

當閒置門檻與 size gate 同時滿足時，它會先保留你的訊息並詢問：

> ⏳ 這個 session 已經閒置了 {gap}。現在恢復很可能會把整段對話從頭重新處理一次（provider 的回覆 cache 很可能已經過期），可能會比平常多消耗不少 token。compact 同樣需要重新處理一次目前的內容來寫摘要，所以如果這個 session 已經很大，也可能消耗不少 token。切換到新 session 可以完全略過這次重新處理，但會失去這段對話的所有記憶。要切換到新 session、先 compact，還是直接繼續？
>
> [🆕 切換到新 session]
> [🔄 先 compact]
> [⚠️ 直接繼續]

請注意，`/compact` 本身也無法免除這項開銷：它的原理是恢復目前（可能已經冷卻的）session，要求它為自己撰寫摘要，因此仍須付出與直接回覆相同的一次性全量 transcript 重新處理成本——分別只在於之後只需付一次，而不是每一輪都要付，因為新產生的 session 會以較小的規模開始。**切換到新 session** 是唯一能完全避免這次重新處理的選項：它不會恢復舊 session，而是直接放棄其內容、完全重新開始——代價是徹底失去那部分內容，而不是將它壓縮成摘要。

選擇**切換到新 session** 會開啟一個全新的空 session，並在其上繼續處理你的訊息——新 session 會以舊 session 名稱加上遞增的 `-newN` 後綴命名（例如 `fix-bug` → `fix-bug-new1` → 再次切換後變成 `fix-bug-new2`），讓你在 `/switch` 中仍能與原始 session 區分開來。選擇**先 compact**會先總結目前的 session，再根據該摘要開啟一個新 session，接著在新 session 上繼續處理你的訊息——命名方式類似，但改用 `-resumeN` 後綴（例如 `fix-bug` → `fix-bug-resume1` → 下次 compact 時變成 `fix-bug-resume2`）。選擇**直接繼續**則只會照常在現有的 session 上繼續。可以用 `LONG_GAP_WARNING_ENABLED=false` 關閉整個檢查機制。
</details>

<details>
<summary><b>Claude session 突然出現 "Failed to authenticate: OAuth session expired and could not be refreshed" 錯誤</b></summary>

即使 `claude auth status` 顯示你已登入，甚至剛重新登入之後，這個問題仍可能發生。Claude Code 平常使用的互動式 OAuth session，可能會單獨在這個 bot 建立 session 所用的 headless、獨立子程序方式下失效，而與你實際的登入狀態無關——這種情況在 Claude Code CLI 自動更新之後曾經出現過，也可能是間歇性的。

如果使用者透過 `/new`、恢復某個 session，或傳送任何訊息即時遇到這個問題，bot 會辨識出這個特定的失敗，並立即回覆修復說明，而不是原始的 CLI 錯誤。

**修復方法**：在執行此 bot 的主機上：

1. 執行 `claude setup-token`，並在開啟的瀏覽器中核准存取。**實際的權杖之後會印在你的終端機（以 `sk-ant-oat01-` 開頭），瀏覽器中不會顯示**——從瀏覽器頁面本身而不是終端機複製內容是常見的錯誤，那樣行不通。這會建立一個長期有效（約 1 年）的驗證權杖——這是 Anthropic 官方支援的 headless/自動化用途機制（與 GitHub Actions 所用的相同）。與互動式 OAuth session 不同，它不依賴於從獨立背景程序中正常重新整理 Keychain/session，因此設定一次之後，預計在到期之前都不需要再次處理。
2. 複製印出的權杖，然後依照你執行此應用程式的方式，用對應的指令儲存它——bot 自身的回覆會自動選擇正確的指令，這裡列出以供參考：
   - 透過 `pip` 或一行式 `install.sh` 安裝（Quick Start 方案 A/B）：`coding-agent-telegram claude-auth <token>`
   - 從 clone 下來的 repository 用 `./startup.sh` 執行（Quick Start 方案 C）：`./startup.sh claude-auth <token>`

   這兩個指令都會將權杖以 `CLAUDE_CODE_OAUTH_TOKEN` 的形式儲存到你的 env 檔案中，並立即重新驗證 Claude 認證，因此你會馬上知道成功或失敗，而不是盲目重新啟動後乾等。
3. 重新啟動 bot，讓執行中的程序套用這項變更。

你也可以跳過這個指令，直接在你的 env 檔案（`.env_coding_agent_telegram`）中自行設定 `CLAUDE_CODE_OAUTH_TOKEN=<token>`——以上兩個指令只是對這項操作的便利封裝，外加自動驗證。
</details>

## 📌 備註

- 本專案面向在自己機器上本地執行 agent 的使用者。
- Telegram bot 是控制介面，不是實際執行環境。
- 如果你運行多個 bot，也可以由同一個 server process 統一管理。
