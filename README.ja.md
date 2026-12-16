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
  <p><strong>軽量・マルチBot・マルチセッション・マルチタスク対応の 24/7 AI Coding Agent</strong></p>
  <p>Telegram からどこでもローカルの AI Coding Agent を操作できます。</p>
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

   ## ✨ このプロジェクトを使う理由
  - ✅ 軽量: 重いフレームワーク不要、挙動が見えやすい
  - ✅ マルチBot: 複数チャット、複数セッションに対応
  - ✅ Telegram で Codex / Copilot / Claude Code CLI を操作できる
  - ✅ エージェントの回答や変更ファイルをコードブロックで確認しやすい
  - ✅ エージェント実行中でも追加入力をキューに積める
  - ✅ ✏️ テキスト、🌄 画像、🎙️ 音声メッセージに対応

   ## 🔁 デバイス/セッションをシームレスに切り替え

  Telegram で始めたセッションを、あとで同じ Codex/Copilot/Claude Code CLI セッションとして PC 上でそのまま続けられます。`/switch` を使えば Telegram とコマンドラインの行き来も簡単です。
  
  - `/switch` でローカルセッションを再開
  - 過去のセッションも利用可能

   ## 🛠️ 典型的なローカルフロー
   ```bash
   coding-agent-telegram # または ./startup.sh を実行
   ```

   ##### Telegram では:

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

→ ワンライナーでセットアップ: 
```
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

<table>
   <tr>
   <td width="65%" valign="top">

   ## 🔐 セキュリティ

- `ALLOWED_CHAT_IDS` によるプライベートチャットのホワイトリスト
- 競合する書き込みを減らすため、1 project につきアクティブな agent は 1 つだけ
- 機密ファイルの diff は非表示
- API キー、トークン、`.env` の値、証明書、SSH キーなど秘密らしい出力は Telegram へ返す前にマスク
- 実行時データは `~/.coding-agent-telegram` 配下に保存
- 既存フォルダでは、変更を伴う Git operation の前に trust 確認を求める場合あり
- サーバーは隠れた外部呼び出しを行いません。すべて自分で管理できます。
- 既定で Codex を sandbox 内（`workspace-write`）で実行するため、`danger-full-access` を許可する必要はありません。sandbox は `.git` への書き込み、ネットワークアクセス、プロジェクト外への書き込みをブロックします。その意味と変更方法は FAQ を参照してください
- Claude Code の統合は、設定可能な permission mode と tool の許可/拒否リストに対応しています
   </td>
   <td width="35%" valign="top">

   ## ✅ 必要なもの

サーバー起動前に次を用意してください:

- Python 3.9 以上
- _@BotFather_ で作成した Telegram Bot Token
- 自分の Telegram Chat ID
- ローカルにインストール済みの Codex CLI または Copilot CLI または Claude Code CLI
- [Codex CLI インストール](https://developers.openai.com/codex/cli) / [Copilot CLI インストール](https://github.com/features/copilot/cli) / [Claude Code CLI インストール](https://code.claude.com/docs/en/quickstart)
- [任意] Whisper、ffmpeg
   </td>
   </tr>
</table>

## 🦞 すでに Openclaw があるのに、なぜこれが必要ですか？
Openclaw は非常に多機能で、Pi-Agent という統合 agent loop も備えています。用途の幅も広く、とても包括的です。私自身も Openclaw が好きで、以前は Openclaw で coding していました。ですが、coding に限ると、組み込みの大きな system prompt や追加 context のせいで、必ずしも最適とは限りません。Claude Code / Codex / Copilot のほうが、coding ではより効率的で、精度が高く、気が散りにくく、まっすぐです。この project は意図的にシンプルで、Codex / Copilot / Claude Code CLI だけを統合します。つまり、Codex / Copilot / Claude Code に直接作業を委ねられます。

## 🆚 Claude Code + Telegram Plugin があるのに、なぜ coding-agent-telegram が必要なのですか？

| 機能 | Claude Code + 公式 Telegram Plugin | coding-agent-telegram（Claude 対応） |
|------|------------------------------------|--------------------------------------|
| Telegram で AI とチャット | ✅ | ✅ |
| ローカルコードの編集とコマンド実行 | ✅ | ✅ |
| あらかじめ起動済みの CLI セッションが必要 | **はい** | **いいえ**（セッションを自動的に開始または再開） |
| 複数の AI プロバイダーをサポート | ❌ Claude のみ | ✅ Claude Code、Codex CLI、GitHub Copilot CLI |
| Telegram からプロジェクトを管理 | ❌ | ✅ `/project` |
| Telegram からブランチを管理 | Git コマンドを手動で実行 | ✅ `/branch` ワークフロー |
| セッションの作成・切り替え | アクティブな Claude セッションのみ | ✅ `/new`、`/switch`、`/current`、`/compact` |
| 既存のローカル CLI セッションを再開 | ❌ | ✅ |
| デバイス間でセッションを継続 | 制限あり | ✅ |
| ワークスペースの同時編集を防止 | ❌ | ✅ 複数のエージェントが同じプロジェクトを同時に編集することを防止 |
| エージェントがビジー時のタスクキュー | ❌ | ✅ |
| 独立したファイルシステムスナップショットと差分取得 | ❌ | ✅ |
| 構造化されたファイル差分を Telegram 上で表示 | ❌ | ✅ |
| シークレットや機密情報を含む差分のフィルタリング | ❌ | ✅ |
| Git ワークフロー内蔵（pull / push / commit） | 手動 | ✅ |
| 複数 Bot のサポート | 複数インスタンスが必要 | ✅ 1 台のサーバーで一元管理 |
| プロジェクト単位の状態管理 | ❌ | ✅ |
| プロバイダーに依存しないアーキテクチャ | ❌ | ✅ |

> **主な違い**
>
> 公式の Claude Code Telegram Plugin は、Telegram を **すでに実行中の 1 つの Claude Code セッション** に接続します。
>
> **coding-agent-telegram** は **Telegram コントロールプレーン** として機能し、単一のインターフェースからプロジェクト、ブランチ、セッション、Git ワークフロー、さらに複数のコーディングエージェント（Claude Code、Codex CLI、GitHub Copilot CLI）を管理できます。

### 🏛️ アーキテクチャ

#### Claude Code + Telegram Plugin

```text
Telegram
    │
    ▼
Claude Code Channel
    │
    ▼
実行中の Claude Code セッション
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
プロジェクト • ブランチ • セッション • キュー • Git • 差分 • シークレットフィルター
```

## 🚀 クイックスタート

### 方法A: ワンライナーのブートストラップスクリプト
```bash
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

### 方法B: `pip` で PyPI からインストール
```bash
pip install coding-agent-telegram
coding-agent-telegram
```

インストールされた `coding-agent-telegram` コマンドには `./startup.sh` と同じ polling watchdog が含まれています。bot がクラッシュした場合や Telegram heartbeat が古くなった場合に再起動し、DNS またはネットワークが利用できない間はバックオフして再試行します。

### 方法C: クローンしたリポジトリから実行
```bash
git clone https://github.com/daocha/coding-agent-telegram
cd coding-agent-telegram
./startup.sh
```

### 🌐 Bot サーバーを起動
##### 初回起動時にアプリが env ファイルを作成し、入力すべき項目を案内します。
##### env ファイルを更新したら、次を再実行してください:
```bash
# 方法A または 方法B に従う場合は、次を実行
coding-agent-telegram

# 方法C に従う場合は、これをもう一度実行
./startup.sh
```

## 🎙️ [任意] 音声文字起こし機能: ローカル OpenAI-Whisper の前提条件を準備

これにより、Telegram のボイスノートに対するローカル Whisper ベースの音声文字起こしを任意で有効にできます。音声ファイルは最大 `20 MB` に制限されます。

```bash
# pip または one-liner install.sh でインストールした場合
coding-agent-telegram-stt-install

# クローンしたリポジトリから使う場合
./install-stt.sh
```

推奨される env 設定:

```text
ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true
OPENAI_WHISPER_MODEL=base
OPENAI_WHISPER_TIMEOUT_SECONDS=120
```

メモ:

- Whisper は選択したモデルを初回利用時に `~/.cache/whisper` へ自動ダウンロードします。
- `OPENAI_WHISPER_MODEL=turbo` を選ぶと、`large-v3-turbo.pt` のダウンロード中に最初の音声文字起こしがタイムアウトしやすくなります。
- 音声メッセージを文字起こしした後、ボットはまず認識したテキストを Telegram に返し、その後でエージェントへ渡します。これにより認識ミスを確認しやすくなります。

## 🔑 Telegram セットアップ

### Bot Token を取得

1. Telegram を開いて `@BotFather` とのチャットを開始します。
2. `/newbot` を送信します。
3. 次の内容に従って設定します:
   - 表示名
   - `bot` で終わるユーザー名
4. BotFather から HTTP API token が返されます。
5. その token を `~/.coding-agent-telegram/.env_coding_agent_telegram` の `TELEGRAM_BOT_TOKENS` に設定します。

### Chat ID を取得

最も確実なのは、自分の bot token で Telegram の `getUpdates` API を使う方法です。

1. 自分の bot とのチャットを開き、`/start` などのメッセージを送ります。
2. `<BOT_TOKEN>` を置き換えて次の URL をブラウザで開きます:

```text
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

3. JSON レスポンスの `chat` オブジェクトを探します。
4. その中の数値 `id` をコピーします。
5. その値を `~/.coding-agent-telegram/.env_coding_agent_telegram` の `ALLOWED_CHAT_IDS` に設定します。

メモ:

- プライベートチャットの Chat ID は通常正の整数です。
- `getUpdates` が空なら、bot にもう一度メッセージを送り、再試行してください。

## 📨 対応メッセージタイプ

このボットが現在受け付けるもの:

- テキストメッセージ
- 写真
- `ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true` が設定され、ローカル Whisper の前提条件がインストールされている場合の音声メッセージと音声ファイル
- Codex と Claude Code のセッションはテキストと画像に対応していますが、Copilot のセッションは現在テキストのみに対応しています。動画はどのプロバイダーもサポートしていません

## 🤖 Telegram コマンド

<table>
  <tr>
    <td width="332"><code>/start [session_name]</code></td>
    <td>まったく新しいタスクを最初から開始します。まずセッション名を尋ねられ（<b>カスタムセッション名を使用</b>を選んで入力するか、<b>デフォルトのセッション名を使用</b>を選択）、続いてプロバイダー、プロジェクト、ブランチを順に選び、最後に新しいセッションを作成します。プロジェクトのボタンには <code>WORKSPACE_ROOT</code> 直下の非表示でないサブフォルダーがページ分割で表示されます。<code>session_name</code> を指定すると名前の確認は省略されます。</td>
  </tr>
  <tr>
    <td width="332"><code>/provider</code></td>
    <td>新しいセッション用のプロバイダーを選択します。選択は変更するまで bot と chat ごとに保存されます。</td>
  </tr>
  <tr>
    <td><code>/model</code></td>
    <td>現在のプロバイダーのモデル一覧から、アクティブなセッションのモデルを選択します。選択はそのセッションの <code>state.json</code> に保存され、セッションを再開するたびに使用されます。新しいセッションを開始すると（<code>/new</code>、新しいセッションへの <code>/switch</code>、または <code>/compact</code>）、常にプロバイダーに設定された既定モデルにリセットされます。</td>
  </tr>
  <tr>
    <td><code>/model &lt;model_id&gt;</code></td>
    <td>選定済みの一覧にない特定のモデル ID を設定します。既知の選択肢でない場合、bot はまず使い捨ての読み取り専用呼び出しで CLI に問い合わせ、その ID が実際に受け入れられるかを保存前に確認します。CLI がそれを拒否した場合は、エラーが chat に返され、何も保存されません。</td>
  </tr>
  <tr>
    <td width="332"><code>/project &lt;project_folder&gt;</code></td>
    <td>現在のプロジェクトフォルダを設定します。フォルダが存在しない場合は作成して trusted として扱います。既存で untrusted の場合は明示的に trust を確認します。</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;new_branch&gt;</code></td>
    <td>現在のプロジェクトで branch を準備または切り替えます。branch が既に存在する場合はその branch を source candidate として扱います。存在しない場合は repository の default branch を source candidate に使います。</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;origin_branch&gt; &lt;new_branch&gt;</code></td>
    <td><code>&lt;origin_branch&gt;</code> を source candidate として branch を準備または切り替えます。どちらの形式でも bot は実在する source choice のみを提示します: <code>local/&lt;branch&gt;</code> と <code>origin/&lt;branch&gt;</code>。片方だけ存在する場合はその選択肢だけが表示され、どちらも無い場合は branch source が無いと通知します。</td>
  </tr>
  <tr>
    <td width="332"><code>/current</code></td>
    <td>現在の bot と chat の アクティブなセッション を表示します。</td>
  </tr>
  <tr>
    <td><code>/status</code></td>
    <td>各 provider の quota 使用状況（5時間・週次の使用率とリセット時刻）を表示します。有料の API 呼び出しは一切発生しません：Codex は常に無料のローカルクエリであり、Claude の数値は bot 経由の直近の実際の Claude 利用からのみ再利用され、「X前に確認」と表示されます（対象は OAuth でログインした Pro/Max アカウントのみ）。2つのウィンドウは個別に管理されるため、一方がすでにリセット時刻を過ぎている場合（またはまだ一度も観測されていない場合）、もう一方に新しいデータがあっても、次の Claude のやり取りで更新されるまで N/A と表示されます。Copilot にはこれに対応する API がないため、利用不可として表示されます。</td>
  </tr>
  <tr>
    <td width="332"><code>/new [session_name]</code></td>
    <td>現在のプロジェクトに新しいセッションを作成します。名前を省略すると実際のセッション ID を使います。プロバイダー、プロジェクト、branch が不足している場合は bot が不足分を案内します。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch</code></td>
    <td>最新のセッションを新しい順で表示します。現在のプロジェクトに対する bot 管理セッションとローカルの Codex/Copilot/Claude Code CLI セッションの両方を含みます。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch page &lt;number&gt;</code></td>
    <td>保存済みセッションの別ページを表示します。</td>
  </tr>
  <tr>
    <td width="332"><code>/switch &lt;session_id&gt;</code></td>
    <td>ID を指定して特定のセッションに切り替えます。ローカル CLI セッションを選ぶと bot がそれを取り込み、そこから続行します。</td>
  </tr>
  <tr>
    <td width="332"><code>/compact</code></td>
    <td>アクティブなセッションから新しい compact 済みセッションを作成し、そこへ切り替えます。</td>
  </tr>
  <tr>
    <td width="332"><code>/commit &lt;git commands&gt;</code></td>
    <td>アクティブなセッション の project 内で、検証済みの <code>git commit</code> 関連コマンドを実行します。<code>ENABLE_COMMIT_COMMAND=true</code> のときだけ利用できます。変更を伴う Git コマンドには trusted project が必要です。</td>
  </tr>
  <tr>
    <td width="332"><code>/diff</code></td>
    <td>アクティブなセッションの project で変更されたファイル名を、追跡済みファイルと未追跡ファイルに分けて表示します。追跡済みファイルには各ファイルの diff を開く inline ボタンが付きます。</td>
  </tr>
  <tr>
    <td width="332"><code>/pull</code></td>
    <td>確認後に、アクティブなセッションのブランチで <code>origin</code> から Git pull します。必要に応じてデフォルト ブランチも更新します。</td>
  </tr>
  <tr>
    <td width="332"><code>/push</code></td>
    <td>現在の アクティブなセッション に対して <code>origin &lt;branch&gt;</code> へ Git push します。push 前に bot が確認します。</td>
  </tr>
  <tr>
    <td width="332"><code>/log</code></td>
    <td>アクティブなセッションの project で最新の Git コミット 5 件を表示します。</td>
  </tr>
  <tr>
    <td width="332"><code>/reset</code></td>
    <td>local または <code>origin</code> のデフォルト／現在のブランチを選択し、<code>git reset --hard</code> を確認します。remote の対象は先に pull されます。</td>
  </tr>
  <tr>
    <td width="332"><code>/abort</code></td>
    <td>現在のプロジェクトで実行中の エージェント実行 を中断します。キューされた質問 がある場合は続行するか確認します。</td>
  </tr>
</table>

<h2>⚙️ 環境変数</h2>

<h3>メイン env ファイルのパス:</h3>

<table>
  <tr>
    <td><code>CODING_AGENT_TELEGRAM_ENV_FILE</code></td>
    <td>アプリに特定の env ファイルを使わせたい場合に指定します。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/.env_coding_agent_telegram</code></td>
    <td>既定の env ファイルの場所です。</td>
  </tr>
  <tr>
    <td><code>./.env_coding_agent_telegram</code></td>
    <td>このローカルファイルがすでに存在する場合にのみ使われます。</td>
  </tr>
</table>

<h3>必須</h3>

<table>
  <tr>
    <td width="332"><code>WORKSPACE_ROOT</code></td>
    <td>プロジェクトディレクトリを含む親フォルダです。</td>
  </tr>
  <tr>
    <td width="332"><code>TELEGRAM_BOT_TOKENS</code></td>
    <td>カンマ区切りの Telegram bot token です。</td>
  </tr>
  <tr>
    <td width="332"><code>ALLOWED_CHAT_IDS</code></td>
    <td>この bot の利用を許可する Telegram プライベート chat ID をカンマ区切りで指定します。</td>
  </tr>
</table>

<h3>よく使う設定</h3>

<table>
  <tr>
    <td width="332"><code>APP_LOCALE</code></td>
    <td>共有 bot メッセージとコマンド説明の UI 言語です。対応値: <code>en</code>, <code>de</code>, <code>fr</code>, <code>ja</code>, <code>ko</code>, <code>nl</code>, <code>th</code>, <code>vi</code>, <code>zh-CN</code>, <code>zh-HK</code>, <code>zh-TW</code>.</td>
  </tr>
  <tr>
    <td><code>DEFAULT_AGENT_PROVIDER</code></td>
    <td>新しいセッションの既定プロバイダーです: <code>codex</code>, <code>copilot</code>, <code>claude</code> のいずれか。既定値: <code>codex</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_BIN</code></td>
    <td>Codex CLI を起動するコマンドです。アプリは <code>.env_coding_agent_telegram</code> の初期化時に、ローカルにインストールされている Codex のパスを自動的に検出します。別の方法として、<code>which codex</code> を使用してパスを確認できます。</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_BIN</code></td>
    <td>Copilot CLI を起動するコマンドです。アプリは <code>.env_coding_agent_telegram</code> の初期化時に、ローカルにインストールされている Copilot のパスを自動的に検出します。別の方法として、<code>which copilot</code> を使用してパスを確認できます。</td>
  </tr>
  <tr>
    <td><code>CLAUDE_BIN</code></td>
    <td>Claude Code CLI を起動するコマンドです。アプリは <code>.env_coding_agent_telegram</code> の初期化時に、ローカルにインストールされている Claude のパスを自動的に検出します。別の方法として、<code>which claude</code> を使用してパスを確認できます。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL</code></td>
    <td>Codex モデルの任意上書きです。空欄なら Codex CLI の既定モデルを使います。例: <code>gpt-5.4</code> <a href="https://developers.openai.com/codex/models" target="_blank">OpenAI Codex/OpenAI models</a></td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL</code></td>
    <td>Copilot モデルの任意上書きです。空欄なら Copilot CLI の既定モデルを使います。例: <code>gpt-5.4</code>, <code>claude-sonnet-4.6</code> <a href="https://docs.github.com/en/copilot/reference/ai-models/supported-models" target="_blank">GitHub Copilot supported models</a></td>
  </tr>
  <tr>
    <td><code>CLAUDE_MODEL</code></td>
    <td>Claude Code モデルの任意上書きです。
    空欄なら Claude Code CLI の既定モデルを使います。
    例: <code>sonnet</code>, <code>opus</code>, <code>haiku</code>
    <a href="https://code.claude.com/docs/en/model-config" target="_blank">Claude Code model configuration</a>
    </td>
  </tr>
  <tr>
    <td><code>CODEX_MODEL_CHOICES</code></td>
    <td><code>/model</code> コマンドが Codex 向けに提示する、カンマ区切りのモデル一覧です。未設定の場合は、同梱の <code>.env.example</code> の値を使用します。</td>
  </tr>
  <tr>
    <td><code>COPILOT_MODEL_CHOICES</code></td>
    <td><code>/model</code> コマンドが Copilot 向けに提示する、カンマ区切りのモデル一覧です。未設定の場合は、同梱の <code>.env.example</code> の値を使用します。</td>
  </tr>
  <tr>
    <td><code>CLAUDE_MODEL_CHOICES</code></td>
    <td><code>/model</code> コマンドが Claude Code 向けに提示する、カンマ区切りのモデル一覧です。未設定の場合は、同梱の <code>.env.example</code> の値を使用します。テンプレートが利用できない場合は <code>sonnet,opus,fable,haiku</code> を使用します。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_APPROVAL_POLICY</code></td>
    <td>Codex の毎回の実行時に渡す approval policy（<code>-c approval_policy=…</code>）。<code>~/.codex/config.toml</code> の設定を上書きします。既定: <code>on-request</code>。これは Codex が sandbox を超える escalation を要求できる設定で、その可否は Codex 設定の <code>approvals_reviewer</code> が判断します。このアプリが approval prompt を Telegram に転送することはありません。reviewer が設定されていない場合は承認する主体がないため、ブロックされた操作は引き続き失敗します。<code>never</code> は Codex が sandbox を超える許可を<i>求める</i>ことが決してないという意味で、sandbox がブロックする操作はすぐに失敗します。どちらの値も sandbox の制限を解除するものでは<b>ありません</b>。FAQ の <i>「…Telegram からだと Codex がブランチの作成…できないのはなぜですか？」</i> を参照してください。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SANDBOX_MODE</code></td>
    <td>Codex の毎回の実行時に渡す sandbox mode（<code>-c sandbox_mode=…</code>）。<code>~/.codex/config.toml</code> の設定を上書きします。<code>read-only</code>、<code>workspace-write</code>、<code>danger-full-access</code> のいずれか。既定: <code>workspace-write</code>: 書き込みはプロジェクトフォルダと一時フォルダ内でのみ許可され、<code>.git</code> は読み取り専用のまま、ネットワークアクセスは無効です。新しい session の作成時は、この設定に関係なく常に <code>read-only</code> で実行されます。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SKIP_GIT_REPO_CHECK</code></td>
    <td>有効にすると Codex の trusted-repo check を常にスキップします。</td>
  </tr>
  <tr>
    <td><code>CLAUDE_PERMISSION_MODE</code></td>
    <td>Claude Code に渡す permission mode です。次のいずれか: <code>default</code>, <code>acceptEdits</code>, <code>plan</code>, <code>auto</code>, <code>dontAsk</code>, <code>bypassPermissions</code>, <code>manual</code>。既定値: <code>bypassPermissions</code>（対話的な terminal で prompt を承認できないため、完全に自律動作します）。</td>
  </tr>
  <tr>
    <td><code>CLAUDE_ALLOWED_TOOLS</code></td>
    <td>Claude Code の permission rule 構文を使った、カンマ区切りの tool 許可リストです。例: <code>Read,Edit,Bash(git *)</code></td>
  </tr>
  <tr>
    <td><code>CLAUDE_DISALLOWED_TOOLS</code></td>
    <td>カンマ区切りの Claude Code tool 拒否リストです。例: <code>Bash(rm *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_COMMIT_COMMAND</code></td>
    <td>Telegram の <code>/commit</code> コマンドを有効にします。既定: <code>false</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>AGENT_HARD_TIMEOUT_SECONDS</code></td>
    <td>単一の エージェント実行 に対するハードタイムアウト。既定: <code>0</code>（無効）。</td>
  </tr>
  <tr>
    <td width="332"><code>LONG_GAP_WARNING_ENABLED</code></td>
    <td>しばらく idle で、かつ再処理が高くつく程度に context が蓄積された session を resume する前に、provider の prompt cache が切れている可能性がある旨を警告し、先に compact するか、そのまま続行するかのボタンを出します。既定: <code>true</code>。詳細は下の FAQ を参照。</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_LONG_GAP_SECONDS</code></td>
    <td>Claude Code の session に対して警告が発火するまでの idle しきい値（秒）。既定: <code>3600</code>（1時間。Claude Code の拡張 prompt cache ウィンドウに合わせています）。</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_LONG_GAP_SECONDS</code></td>
    <td>Codex の session に対して警告が発火するまでの idle しきい値（秒）。既定: <code>3600</code>（1時間。Claude と同じ値です。OpenAI は Codex について idle ベースの cache 失効時間を文書化しておらず、また Codex 自身の cache は Claude より短命なことが多いため、Claude の閾値に合わせても精度は損なわれません。size gate と組み合わせることで小さい session が警告を出さないようにもしています）。</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_LONG_GAP_SECONDS</code></td>
    <td>Copilot の session に対して警告が発火するまでの idle しきい値（秒）。既定: <code>0</code>（無効）。GitHub 公式ドキュメントによれば Copilot CLI に inactivity timeout はなく、すでに context を自前で（使用率 80〜95% あたりで）native に auto-compact しています。ここには警告すべき idle 起因のリスクがないため、存在しない API を仮定するのではなく Copilot 自身の仕組みに任せています。それでも Copilot に idle ベースの通知が欲しい場合は正の値を設定してください。</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_TEXT_FILE_MAX_BYTES</code></td>
    <td>実行ごとの diff 用に 実行前後のスナップショット を作る際、bot がテキストとして読む最大ファイルサイズです。既定: <code>200000</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>MAX_TELEGRAM_MESSAGE_LENGTH</code></td>
    <td>応答を分割する前に使う最大メッセージサイズ。既定: <code>3000</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SENSITIVE_DIFF_FILTER</code></td>
    <td>機密ファイルの diff を隠します。既定: <code>true</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SECRET_SCRUB_FILTER</code></td>
    <td>tokens、keys、<code>.env</code> 値、certificates などの秘密らしい出力を Telegram 送信前にマスクします。既定: <code>true</code>（強く推奨）。</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_INCLUDE_PATH_GLOBS</code></td>
    <td>一致するパスを diff に強制的に含めます。例: <code>.github/*,.profile.test,.profile.prod</code></td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_EXCLUDE_PATH_GLOBS</code></td>
    <td>パッケージ既定値に加えて diff 除外を追加します。例: <code>.*,personal/*,sensitive*.txt</code> 注: <code>.*</code> は 隠しディレクトリ内のファイルも含む隠しパス に一致します。</td>
  </tr>
</table>


<h3>音声文字起こし</h3>

<table>
  <tr>
    <td width="332"><code>ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT</code></td>
    <td>デフォルト: <code>false</code>。<code>true</code> の場合、音声メッセージと音声ファイルの認識を有効にします。必要なバイナリやライブラリを起動時に確認し、不足していればインストールを案内します。</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_MODEL</code></td>
    <td>Whisper STT で使うモデルです。デフォルト: <code>base</code><br />利用可能なモデル: <code>tiny</code> 約 <code>72 MB</code>、<code>base</code> 約 <code>139 MB</code>、<code>large-v3-turbo</code> 約 <code>1.5 GB</code><br />モデルは最初の音声メッセージ時に自動でダウンロードされます。一般用途では <code>base</code> を推奨します。より高い精度や品質が必要なら <code>turbo</code> を試してください。</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_TIMEOUT_SECONDS</code></td>
    <td>デフォルト: <code>120</code>。STT プロセスのタイムアウトです。通常は十分高速ですが、<code>turbo</code> を選ぶと最初の音声メッセージでモデルをダウンロードする間に、回線速度によってはタイムアウトすることがあります。</td>
  </tr>
</table>

<h3>状態とログ</h3>

<table>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json</code></td>
    <td>セッション状態のメインファイル。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json.bak</code></td>
    <td>状態のバックアップファイル。</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/logs</code></td>
    <td>ログディレクトリ。</td>
  </tr>
</table>

例:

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

## 🧠 セッション管理

セッションは次の単位で分かれます:

- Telegram bot
- Telegram chat

そのため、同じ Telegram アカウントでも複数の bot を使い分けながらセッションを混在させずに運用できます。

例:

- Bot A + あなたの chat -> backend 作業
- Bot B + あなたの chat -> frontend 作業
- Bot C + あなたの chat -> infra 作業

アクティブなセッション はさらに次にも紐づきます:

- プロジェクトフォルダー
- プロバイダー
- 利用可能なら branch 名

<details>
<summary><b>各セッションに保存される内容</b></summary>

- セッション名
- プロジェクトフォルダー
- branch 名
- プロバイダー
- timestamps
- その bot/chat スコープでの アクティブなセッション 選択
</details>

### 🔓 ワークスペース同時実行ロック

**プロジェクトフォルダー** ごとに同時に動ける エージェント実行 は 1 つだけです。どの chat や Telegram bot から起動したかは関係ありません。

- **プロジェクトは使用中**: その workspace ですでに エージェント実行 が動いている状態
- **エージェントは使用中**: その 1 つの run が現在の依頼をまだ処理中の状態

2 つの agent が同じ workspace に同時に書き込まないように、この制約を設けています。競合する編集やデータ破損の可能性を減らすためです。

同じ project で既に agent が動作中なら、bot はすぐに次のように返します:

> ⏳ この project ではすでに agent が実行中です。完了するまで待ってください。

lock はディスクではなくメモリ上に保持されるため、agent 完了・失敗・server 再起動時に自動で解放されます。

### Claude からの質問

Claude は構造化された `AskUserQuestion` リクエストを使って Telegram に選択肢を表示します。複数の質問や複数選択にも対応しています。回答を選んで **回答を送信** を押すか、回答や新しい質問を入力してください。入力したテキストはキューで待機せず、回答を待っている Claude のリクエストにすぐに渡されます。キャンセルで質問を閉じ、`/abort` で実行を停止できます。リクエストの終了時やボットの再起動時に、ボタンは無効になります。

Claude の通常の文章や番号付きリストからボタンが作られることはありません。Codex と Copilot は従来のテキストに基づく回答ショートカットを引き続き使用します。これらのボタンは任意で、入力した追加質問を妨げません。

この機能は Agent SDK でも使われる Claude CLI の双方向 `stream-json` 制御プロトコルを使用します。SDK への依存関係を追加せず、必要な Python バージョンも変更しません。接続時のハンドシェイクは Claude Code 2.1.284 で確認しました。Claude Code は最新の状態に保ってください。`dontAsk` を設定するか `AskUserQuestion` を禁止すると、構造化された質問は無効になります。ボットがこれらの権限設定を上書きすることはありません。

### 💬 キューされた質問

現在の project で既に エージェント実行 が動いている場合、後から送られたテキストメッセージは拒否されずに queue されます。

- 新しい質問はディスク上の queued-questions file に追記されます
- 現在の agent は先の依頼をそのまま処理し続けます
- run が正常終了すると、bot は queue 内の質問の処理を自動で開始します

現在の run が abort され、まだ キューされた質問 が残っている場合は自動継続しません。残りを続けるかどうか、まとめて処理するか 1 件ずつ処理するかを bot が確認します。

## ⚠️ Diff（ファイル変更）

_各 エージェント実行 のたびに、bot はプロジェクトの軽量な 実行前後のスナップショット も取得し、変更ファイルの要約と diff を Telegram に送ります。この スナップショット は Codex や Copilot、Claude Code ではなく、bot 自身が作成します。_

**Snapshot のポイント:**

- app は run の前後で プロジェクトディレクトリ を走査します
- 通常のテキストファイルでは、git head diff よりも 実行ごとのスナップショット差分 を優先します
- 一般的な依存関係、キャッシュ、実行時ディレクトリ も除外されます
- binary ファイル と `SNAPSHOT_TEXT_FILE_MAX_BYTES` を超える ファイル は text として読み込みません
- 非常に大きな project では、この追加走査によって I/O と memory の負荷が増えることがあります
- スナップショット で text として表現できない ファイル は、可能なら `git diff` に fallback します
- 大きい ファイル や非 text ファイル では、diff を省略して短いメッセージに置き換えることがあります

Snapshot の除外ルールは パッケージ resource にあります:

- `src/coding_agent_telegram/resources/snapshot_excluded_dir_names.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_dir_globs.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_file_globs.txt`

これらの既定値は、インストール済み パッケージ を編集せずに 環境設定ファイル から上書きできます:

- `SNAPSHOT_INCLUDE_PATH_GLOBS`
  一致した path を diff に強制的に含めます。
  例: `.github/*,.profile.test,.profile.prod`

- `SNAPSHOT_EXCLUDE_PATH_GLOBS`
  パッケージ 既定値に追加の diff 除外を加えます。
  例: `.*,personal/*,sensitive*.txt`
  注: `.*` は 隠しディレクトリ内のファイルも含む隠しパス に一致します。

include と exclude の両方が一致した場合は include が優先されます。

## 🌿 Branch の動作

bot は project と branch をひとまとまりとして扱います。

- project を選んでも、無関係な branch を勝手に選びません
- branch が必要なときは、bot が選択を求めます
- セッション関連メッセージで branch を表示するときは、プロジェクトと branch を一緒に表示します

branch を作成または切り替えるとき、bot は source を明示的に案内します:

- <code>local/&lt;branch&gt;</code>: ローカル branch を source に使う
- <code>origin/&lt;branch&gt;</code>: remote branch から更新してから切り替える

保存済みセッションの branch と現在の repository branch が一致しない場合、bot はそのまま続行しません。どちらの branch を使うか確認します:

- 保存済みセッションの branch を使う
- 現在の repository branch を使う

希望する source branch が存在しない場合は、生の Git error にせず、default branch と current branch を元に fallback source を提案します。

## 🔐 Git trust の動作

- 既存 folder は `CODEX_SKIP_GIT_REPO_CHECK` に従います
- `/project <name>` で作成した folder は、この app により trusted として扱われます
- 既存 folder を `/project <name>` で選択した場合は、Telegram prompt で trust を確認するまで untrusted のままです
- そのため、新しく作成した プロジェクトフォルダー はすぐに使えます
- `/commit` は `ENABLE_COMMIT_COMMAND` で完全に無効化できます
- 変更を伴う `/commit` 操作は trusted project でのみ許可されます

## 🪵 ログ

log は **stdout とローテーションする ログファイル の両方**に書き込まれます:

- `~/.coding-agent-telegram/logs`（10 MB でローテーション、3 世代保持）

> **注意:** terminal を見ながら同時に ログファイル を tail すると、各メッセージが 2 回表示されます。これは想定どおりです。どちらか一方だけを見てください。

<details>
<summary><b>よく記録されるイベント</b></summary>

- bot 起動と polling 開始
- project 選択
- セッション作成
- セッション切り替え
- アクティブなセッション の表示
- 通常の run 実行（切り詰められた prompt を含む audit log 行も含む）
- resume 失敗後のセッション置き換え
- warning と runtime error
</details>

## 🗂️ プロジェクト構成

- `src/coding_agent_telegram/`
  アプリ本体コード

- `tests/`
  テストスイート

- `startup.sh`
  ローカル bootstrap / 起動エントリーポイント

- `src/coding_agent_telegram/resources/.env.example`
  repo 起動と package インストールの両方で使う canonical な environment template

- `pyproject.toml`
  パッケージング と 依存関係 の設定

## 📦 リリース版の付け方

package version は Git tag から導出されます。

- TestPyPI/testing: `v2026.3.26.dev1`
- PyPI prerelease: `v2026.3.26rc1`
- PyPI stable: `v2026.3.26`

## ❓ FAQ / トラブルシューティング

<details>
<summary><b>ターミナルの <code>codex</code> ではできるのに、Telegram からだと Codex がブランチの作成、コミット、Gradle/SwiftPM の実行をできないのはなぜですか？</b></summary>

sandbox 自体は同じでも、このアプリは Codex を固定の policy で実行しており、実際にはターミナルよりも厳しくなるためです。

このアプリは Codex を実行するたびに `-c approval_policy=$CODEX_APPROVAL_POLICY -c sandbox_mode=$CODEX_SANDBOX_MODE` を渡し、`~/.codex/config.toml` の設定を**上書き**します。既定値は `on-request` と `workspace-write` です。

**`workspace-write` で許可されること**

| | 許可されるか |
|---|---|
| 任意のファイルの読み取り | はい |
| プロジェクトフォルダ、`/tmp`、`$TMPDIR` 内への書き込み | はい |
| プロジェクト内の `.git` への書き込み（ブランチ作成、コミット、`git worktree add`） | **いいえ**、`.git` は読み取り専用 |
| プロジェクト内の `.codex`、`.agents` への書き込み | いいえ |
| ホームフォルダ配下への書き込み（例: `~/.gradle`、`~/Library/Caches`、`~/.cache`、`~/.pyenv/shims`） | いいえ |
| ローカルソケットを含むネットワークアクセス | いいえ |

**`never` の意味**

`never` は「決してブロックされない」という意味では**ありません**。Codex が sandbox で与えられた以上の権限を*求める*ことが決して許されない、という意味です。そのため、ブロックされた操作はすべてその場で失敗します。Codex session でよく見られる症状:

- Codex が `.git` には読み取り専用のアクセスしかなく、ブランチの作成やコミットができないと言う
- Gradle: `Could not create service of type FileLockContentionHandler … java.net.SocketException: Operation not permitted`
- SwiftPM: `… is not accessible or not writable, disabling user-level cache features` の後に `unable to open output file '~/.cache/clang/ModuleCache/…'`
- `pyenv: cannot rehash: ~/.pyenv/shims isn't writable`

**ターミナルでこの問題が起きない理由**

対話的な `codex` session も通常は同じ `workspace-write` sandbox で動きますが、`approval_policy=on-request` が使われます。コマンドがそれ以上の権限（`.git` への書き込み、ダウンロード、プロジェクト外の cache など）を必要とすると、Codex は escalation request を付けてそのコマンドを再実行します。`~/.codex/config.toml` で自動 reviewer（例: `approvals_reviewer = "guardian_subagent"`）を設定している場合、その reviewer が request を承認または拒否するため、prompt は一切表示されません。つまりターミナルは実際には sandbox を*超えて*いて、それを静かに行っているだけです。`never` ではその経路自体が存在しません。既定の `on-request` では経路はありますが、reviewer が設定されている場合に限られます。

**設定の選び方**

| `CODEX_APPROVAL_POLICY` + `CODEX_SANDBOX_MODE` | Telegram での prompt | sandbox を超えられるか |
|---|---|---|
| `never` + `workspace-write` | なし | いいえ。ブロックされた操作は失敗します。 |
| `on-request` + `workspace-write`（既定） | なし（このアプリは prompt を転送しません） | Codex 設定に request を承認する `approvals_reviewer` がある場合のみ。ない場合は誰も承認できないため、承認されないものと考えてください。 |
| `never` + `danger-full-access` | なし | sandbox はありません。Codex はあなたのユーザーアカウントができることを何でも実行できます。 |

`on-request`（既定）は `never` より Codex の権限を狭めるのではなく、*広げます*: sandbox は同じで、reviewer が同意すればそこから抜け出す手段が加わります。ブロックされた操作を、escalation を要求せずにすぐ失敗させたい場合は `never` を選んでください。bot をターミナルと同じように動かしたく、すでにそこで自動 reviewer を使っている場合は `on-request` のままにしてください。`danger-full-access` は、完全に信頼できるプロジェクトと prompt に対してのみ選んでください。

**session で何が起きたかを確認する**

Codex の session ログは `~/.codex/sessions/YYYY/MM/DD/rollout-*-<session-id>.jsonl` にあります。sandbox による拒否を見つけるにはファイル内で `Operation not permitted` や `not writable` を、escalation request を見つけるには `require_escalated` を検索してください。`turn_context` エントリには、その turn が実際に使った `approval_policy` と sandbox が記録されています。
</details>

<details>
<summary><b>普通のターミナルで <code>claude --resume</code> を実行しても、Telegram から作った session が表示されないのはなぜですか？</b></summary>

これは Claude Code CLI の想定どおりの挙動であり、このアプリのバグではありません。

この bot が作る session は、Claude Code の headless な `-p`/print モードを通じて実行されます。Claude Code はそうやって開始された session を transcript 上で `entrypoint: "sdk-cli"` としてマークします。これは、ターミナルで直接 `claude` と入力して始めた session の `entrypoint: "cli"` とは異なります。session ID を指定しない対話的な `claude --resume` ピッカーは `cli` entrypoint の session しか一覧表示しません — headless / SDK 駆動の実行は意図的に隠されており、手動で再開すべき会話ではなく自動化の出力として扱われます。

session データ自体が失われたり別物になったりしているわけではありません。`~/.claude/projects/<encoded-project-path>/<session-id>.jsonl` に保存された、ごく普通の resume 可能な Claude Code session です。ID さえ分かれば直接 resume できます。

```bash
claude --resume <session-id>
```

このアプリが native の picker に頼らず独自の session discovery（`/switch` が使用）を持っているのはまさにこのためです — JSONL ファイルを直接スキャンしてプロジェクトパスで照合するので、単純な `claude --resume` には決して現れなくても、Telegram で作った session はここに表示されます。

Codex と Copilot は自分たちの resume/list コマンドでこの「対話的 vs headless」という区別をしないため、これらの provider の session は普通のターミナルでも問題なく表示され続けます。
</details>

<details>
<summary><b>このアプリは Claude Code のターミナルを直接使う場合より多くの token を消費しますか？</b></summary>

呼び出しごとの本質的な overhead の違いによるものではありません — headless（`-p`）も対話的な Claude Code も、同じ下層プロトコルと同じ課金体系を使っています。しかし実際には、24時間365日の Telegram 利用は、典型的なターミナル利用よりも顕著に多くの token を消費し得ます。それには重なり合う2つの理由があります。

- **session が際限なく肥大化しうる。** bot は同じ session を何時間、何日にもわたって都合よく resume し続けるため、rotate しない限り数百 turn・数メガバイトの transcript が積み上がることがあります。対話的なターミナルであれば、タスクを終えて次回は新しく始めるのが自然で、context は小さく保たれやすいです。
- **Telegram メッセージ間の idle 間隔が prompt cache を失効させる。** Claude の prompt cache は TTL が短いです。その window 内に返信すれば、続く turn は安価な cache read で済みます。長い間隔が空くと（例えば寝て翌朝返信するなど）、次のメッセージ送信時に蓄積された context 全体を、はるかに高価な cache write としてゼロから再処理しなければなりません — しかもこのコストは、その時点までに session がどれだけ大きくなっているかに比例して増えます。だからこそ、たとえ「ピーク」時間帯より前でも、その日最初のメッセージを送った瞬間に使用量が跳ね上がることがあるのです。

**軽減策:** session を無期限に走らせ続けるのではなく、特に長時間 idle だったと気づいたときは、長く使う session に対して定期的に `/compact`（このアプリが Telegram コマンドとしてサポート）を実行してください。関連のない作業には新しく `/new` session を始めることも、context — ひいてはコスト — を抑えるのに役立ちます。

このアプリは今ではこれを自動でも行います。provider ごとに2つの signal を組み合わせることで、実際に問題になりそうなときだけ割り込むようにしています: idle しきい値（`CLAUDE_LONG_GAP_SECONDS` / `CODEX_LONG_GAP_SECONDS` / `COPILOT_LONG_GAP_SECONDS`）に加えて、session がすでに蓄積した context の量（idle が長くても小さく安価な session なら、ゼロから再処理してもたいしたことがないため警告をスキップします）です。既定値は Claude Code と Codex がともに1時間 — Claude の数字は実際の証跡に基づいていますが（上記参照）、OpenAI は Codex について文書化していないものの、Codex 自身の cache は Claude より短命なことが多いため、Claude の閾値に合わせても精度は損なわれず、単に割り込みが減るだけです（今回 size gate と組み合わせたことでなおさらです）。Copilot は既定で無効です。[GitHub 公式ドキュメント](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management)によれば Copilot CLI に inactivity timeout はなく、すでに context を自前で（使用率 80〜95% あたりで）native に auto-compact しているため、idle に関して警告すべきことは何もなく、独自の仕組みを仮定するのではなく Copilot 自身の仕組みに任せています。それでも Copilot に idle ベースの通知が欲しい場合は `COPILOT_LONG_GAP_SECONDS` に正の値を設定してください。

しきい値と size gate の両方を満たすと、あなたのメッセージを保留してこう尋ねます。

> ⏳ この session は {gap} の間 idle でした。今 resume すると会話全体をゼロから再処理する可能性が高く（provider の応答 cache はおそらく失効しています）、通常よりかなり多くの token を消費するおそれがあります。compact も要約を作成するために現在のコンテキストを一度再処理するため、この session がすでに大きい場合は同様に多くの token を消費する可能性があります。新しい session に切り替えれば、この再処理を完全に回避できますが、その代わりこれまでの会話の記憶は一切引き継がれません。新しい session に切り替えますか、先に compact しますか、それともそのまま続行しますか？
>
> [🆕 新しい session に切り替え]
> [🔄 先に compact]
> [⚠️ そのまま続行]

`/compact` 自体もこのコストと無縁ではないことに注意してください: 現在の（おそらく冷えた）session を resume して自分自身を要約するよう求める仕組みなので、ただ返信する場合と同じ 1 回限りの transcript 全体の再処理コストを負います — 違いは、結果として得られる session が小さく始まるため、それ以降の毎ターンではなく一度だけそのコストを支払えばよいという点です。**新しい session に切り替え** は、その再処理を完全に回避できる唯一の選択肢です: 古い session を一度も resume せずにそのコンテキストを手放し、完全にゼロから始めます — その代償として、コンテキストを要約に圧縮するのではなく完全に失います。

**新しい session に切り替え** を選ぶと、まったく新しい空の session を開始し、そこであなたのメッセージを続行します — 名前は元の session 名に `-newN` という連番のサフィックスを付けたもの（例: `fix-bug` → `fix-bug-new1` → 再度切り替えると `fix-bug-new2`）になるので、`/switch` でも元の session と区別できます。**先に compact** を選ぶと、session を要約し、その要約から新しい session を開始したうえで、あなたのメッセージをその新しい session 上で続行します — 同様に命名されますが、代わりに `-resumeN` サフィックスが付きます（例: `fix-bug` → `fix-bug-resume1` → 次の compaction で `fix-bug-resume2`）。**そのまま続行** を選ぶと、既存の session 上でいつもどおり続行するだけです。この仕組み全体は `LONG_GAP_WARNING_ENABLED=false` で無効化できます。
</details>

<details>
<summary><b>Claude セッションが突然「Failed to authenticate: OAuth session expired and could not be refreshed」で失敗する</b></summary>

これは `claude auth status` がログイン済みと報告している場合でも、再ログイン直後であっても発生することがあります。Claude Code が通常使用するインタラクティブな OAuth セッションは、実際のログインには問題がなくても、この bot がセッションを作成する headless かつ切り離された subprocess 方式に限って動作しなくなることがあります — これは Claude Code CLI の自動更新後に観測されており、断続的に発生することもあります。

ユーザーが `/new`、再開したセッション、または任意のメッセージでリアルタイムにこれに遭遇した場合、bot はこの特定の失敗を認識し、生の CLI エラーの代わりに修正手順を即座に返信します。

**修正するには**、この bot を実行しているホスト上で:

1. `claude setup-token` を実行し、開いたブラウザでアクセスを承認してください。**実際のトークンはその後ターミナルに表示されます（`sk-ant-oat01-` で始まります）。ブラウザ側には表示されません** — ターミナルではなくブラウザのページから何かをコピーしてしまうのはよくある間違いで、それでは動作しません。これにより長期間有効な（約 1 年間の）認証トークンが作成されます。これは headless/自動化用途向けの Anthropic 公式にサポートされた仕組みで（GitHub Actions でも使われているものと同じです）、インタラクティブな OAuth セッションとは異なり、切り離されたバックグラウンドプロセスからの Keychain・セッションリフレッシュの動作に依存しません。そのため一度設定すれば、期限が来るまで再度触る必要はないと想定されます。
2. 表示されたトークンをコピーし、このアプリの実行方法に合ったコマンドで保存してください — bot 自身の返信が自動的に正しいものを選びますが、参考までに:
   - `pip` またはワンライナーの `install.sh` でインストールした場合（Quick Start 方法A/B）: `coding-agent-telegram claude-auth <token>`
   - クローンしたリポジトリから `./startup.sh` で実行している場合（Quick Start 方法C）: `./startup.sh claude-auth <token>`

   どちらのコマンドも、トークンを env ファイルに `CLAUDE_CODE_OAUTH_TOKEN` として保存し、Claude の認証を即座に再チェックします。そのため、ブラインドな再起動と祈りではなく、その場で成功/失敗が分かります。
3. bot を再起動して、実行中のプロセスに変更を反映させてください。

コマンドを使わずに、env ファイル（`.env_coding_agent_telegram`）に直接 `CLAUDE_CODE_OAUTH_TOKEN=<token>` を自分で設定することもできます — 上記の 2 つのコマンドは、まさにそれを行い、さらに検証も行う便利なラッパーにすぎません。
</details>

## 📌 メモ

- このプロジェクトは、自分のマシンで agent をローカル実行するユーザー向けです。
- Telegram bot は操作面であり、実行環境そのものではありません。
- 複数の bot を使っていても、1 つの server process でまとめて管理できます。
