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
  <p><strong>가볍고, 멀티 봇/멀티 세션/멀티태스킹을 지원하는 24/7 AI Coding Agent</strong></p>
  <p>Telegram으로 어디서나 로컬 AI Coding Agent를 제어하세요.</p>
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

   ## ✨ 왜 써야 하나요
  - ✅ 가벼움: 무거운 프레임워크 없이 투명한 동작
  - ✅ 멀티 봇: 여러 채팅, 여러 세션 지원
  - ✅ Telegram 으로 Codex / Copilot / Claude Code CLI 를 제어
  - ✅ 에이전트 응답과 변경 파일을 코드 블록으로 쉽게 검토
  - ✅ 에이전트가 작업 중일 때도 후속 질문을 큐에 저장
  - ✅ ✏️ 텍스트, 🌄 이미지, 🎙️ 음성 메시지 지원

   ## 🔁 기기/세션 간 자연스러운 전환

  Telegram에서 시작한 세션을 나중에 컴퓨터에서 같은 Codex/Copilot/Claude Code CLI 세션으로 이어서 작업할 수 있습니다. `/switch`만으로 Telegram과 터미널 사이를 자연스럽게 오갈 수 있습니다.
  
  - `/switch`로 로컬 세션 이어서 작업
  - 이전 세션도 지원

   ## 🛠️ 일반적인 로컬 흐름
   ```bash
   coding-agent-telegram # 또는 ./startup.sh 실행
   ```

   ##### Telegram에서:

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

→ 원라인 설치: 
```
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

<table>
   <tr>
   <td width="65%" valign="top">

   ## 🔐 보안

- `ALLOWED_CHAT_IDS` 기반 private chat whitelist
- 충돌 쓰기를 줄이기 위해 project 당 하나의 활성 agent 만 허용
- 민감한 파일 diff 는 숨김 처리
- API 키, 토큰, `.env` 값, 인증서, SSH 키 등 비밀로 보이는 출력은 Telegram 으로 보내기 전에 마스킹
- 런타임 앱 데이터는 `~/.coding-agent-telegram` 아래에 저장
- 기존 폴더는 변경성 Git operation 전에 trust 확인을 요구할 수 있음
- 서버는 숨겨진 외부 호출을 하지 않습니다. 모든 제어권은 사용자에게 있습니다.
- 기본적으로 Codex 를 sandbox (`workspace-write`) 안에서 실행하므로 `danger-full-access` 를 허용할 필요가 없습니다. sandbox 는 `.git` 쓰기, 네트워크 접근, 프로젝트 밖으로의 쓰기를 차단합니다. 그 의미와 변경 방법은 FAQ 를 참고하세요
- Claude Code 통합은 설정 가능한 permission mode 와 tool allow/deny 목록을 지원합니다
   </td>
   <td width="35%" valign="top">

   ## ✅ 요구 사항

서버를 시작하기 전에 다음을 준비하세요:

- Python 3.9 이상
- _@BotFather_ 에서 만든 Telegram bot token
- 자신의 Telegram chat ID
- 로컬에 설치된 Codex CLI 및/또는 Copilot CLI 및/또는 Claude Code CLI
- [Codex CLI 설치](https://developers.openai.com/codex/cli)
- [Copilot CLI 설치](https://github.com/features/copilot/cli)
- [Claude Code CLI 설치](https://code.claude.com/docs/en/quickstart)
- [선택 사항] Whisper, ffmpeg
   </td>
   </tr>
</table>

## 🦞 이미 Openclaw 가 있는데 왜 이것이 필요한가요?
Openclaw 는 매우 다양한 기능을 제공하고 Pi-Agent 라는 통합 agent loop 도 갖추고 있습니다. 더 폭넓은 use case 를 위한 상당히 종합적인 도구입니다. 저도 Openclaw 를 좋아하고 예전에는 Openclaw 로 coding 했습니다. 하지만 coding 에 한정하면, 내장된 큰 system prompt 와 추가 context 때문에 항상 최선의 선택은 아닙니다. Claude Code / Codex / Copilot 는 coding 에서 더 효율적이고, 더 정확하며, 덜 산만하고, 더 직접적입니다. 이 project 는 의도적으로 단순하며 Codex / Copilot / Claude Code CLI 만 통합합니다. 즉, Codex / Copilot / Claude Code 에 직접 일을 맡길 수 있습니다.

## 🆚 이미 Claude Code + Telegram Plugin이 있는데, 왜 coding-agent-telegram이 필요한가요?

| 기능 | Claude Code + 공식 Telegram Plugin | coding-agent-telegram (Claude 지원) |
|------|------------------------------------|--------------------------------------|
| Telegram에서 AI와 채팅 | ✅ | ✅ |
| 로컬 코드 편집 및 명령 실행 | ✅ | ✅ |
| 이미 실행 중인 CLI 세션 필요 | **예** | **아니요** (세션을 자동으로 시작하거나 이어서 사용) |
| 여러 AI 제공업체 지원 | ❌ Claude만 지원 | ✅ Claude Code, Codex CLI, GitHub Copilot CLI |
| Telegram에서 프로젝트 관리 | ❌ | ✅ `/project` |
| Telegram에서 브랜치 관리 | Git 명령을 수동으로 실행 | ✅ `/branch` 워크플로 |
| 세션 생성 및 전환 | 현재 활성화된 Claude 세션으로 제한 | ✅ `/new`, `/switch`, `/current`, `/compact` |
| 기존 로컬 CLI 세션 이어서 사용 | ❌ | ✅ |
| 여러 기기에서 세션 연속성 | 제한적 | ✅ |
| 동일한 워크스페이스에 대한 동시 작업 방지 | ❌ | ✅ 여러 에이전트가 동일한 프로젝트를 동시에 수정하지 못하도록 방지 |
| 에이전트가 작업 중일 때 작업 대기열 | ❌ | ✅ |
| 독립적인 파일 시스템 스냅샷 및 Diff | ❌ | ✅ |
| Telegram에서 구조화된 파일 Diff 보기 | ❌ | ✅ |
| Secret 및 민감한 Diff 필터링 | ❌ | ✅ |
| 내장 Git 워크플로 (pull / push / commit) | 수동 | ✅ |
| 여러 Bot 지원 | 여러 인스턴스 필요 | ✅ 단일 서버에서 관리 |
| 프로젝트 단위 상태 관리 | ❌ | ✅ |
| Provider에 독립적인 아키텍처 | ❌ | ✅ |

> **핵심 차이점**
>
> 공식 Claude Code Telegram Plugin은 Telegram을 **이미 실행 중인 하나의 Claude Code 세션**에 연결합니다.
>
> **coding-agent-telegram**은 **Telegram 제어 플랫폼(Control Plane)** 역할을 하며, 하나의 인터페이스에서 프로젝트, 브랜치, 세션, Git 워크플로 및 여러 코딩 에이전트(Claude Code, Codex CLI, GitHub Copilot CLI)를 관리할 수 있습니다.

### 🏛️ 아키텍처

#### Claude Code + Telegram Plugin

```text
Telegram
    │
    ▼
Claude Code Channel
    │
    ▼
실행 중인 Claude Code 세션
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
프로젝트 • 브랜치 • 세션 • 대기열 • Git • Diff • Secret 필터
```

## 🚀 빠른 시작

### 방법 A: 한 줄 부트스트랩 스크립트
```bash
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

### 방법 B: `pip`으로 PyPI 설치
```bash
pip install coding-agent-telegram
coding-agent-telegram
```

설치된 `coding-agent-telegram` 명령에는 `./startup.sh`와 동일한 폴링 watchdog이 포함되어 있습니다. 봇이 충돌하거나 Telegram heartbeat가 오래되면 봇을 재시작하며, DNS 또는 네트워크를 사용할 수 없는 동안에는 backoff를 적용해 재시도합니다.

### 방법 C: 저장소를 clone해서 실행
```bash
git clone https://github.com/daocha/coding-agent-telegram
cd coding-agent-telegram
./startup.sh
```

### 🌐 Bot 서버 시작
##### 첫 실행 시 앱이 env 파일을 만들고 어떤 항목을 채워야 하는지 알려줍니다.
##### env 파일을 수정한 뒤 다시 실행하세요:
```bash
# 방법 A 또는 방법 B를 따르는 경우 다음을 실행
coding-agent-telegram

# 방법 C를 따르는 경우 이것을 다시 실행
./startup.sh
```

## 🎙️ [선택 사항] 음성 텍스트 변환 기능: 로컬 OpenAI-Whisper 전제 조건 준비

이 기능을 사용하면 Telegram 음성 노트에 대해 로컬 Whisper 기반 음성-텍스트 기능을 선택적으로 활성화할 수 있습니다. 오디오 파일은 최대 `20 MB` 까지만 지원됩니다.

```bash
# pip 으로 설치한 경우
coding-agent-telegram-stt-install

# 클론한 저장소에서 실행하는 경우
./install-stt.sh
```

권장 env 설정:

```text
ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true
OPENAI_WHISPER_MODEL=base
OPENAI_WHISPER_TIMEOUT_SECONDS=120
```

참고:

- Whisper 는 선택한 모델을 처음 사용할 때 `~/.cache/whisper` 로 자동 다운로드합니다.
- `OPENAI_WHISPER_MODEL=turbo` 를 선택하면 `large-v3-turbo.pt` 를 다운로드하는 동안 첫 음성 전사가 시간 초과에 걸릴 가능성이 더 높습니다.
- 음성 메시지를 전사한 뒤 봇은 먼저 인식된 텍스트를 Telegram 에 다시 보여주고, 그 다음 에이전트에 전달합니다. 그래서 인식 오류를 확인하기 쉽습니다.

## 🔑 Telegram 설정

### Bot Token 받기

1. Telegram을 열고 `@BotFather` 와 대화를 시작합니다.
2. `/newbot` 을 보냅니다.
3. 다음 항목에 따라 진행합니다:
   - 표시 이름
   - `bot` 으로 끝나는 bot 사용자명
4. BotFather가 HTTP API token 을 반환합니다.
5. 그 token 을 `~/.coding-agent-telegram/.env_coding_agent_telegram` 의 `TELEGRAM_BOT_TOKENS` 에 넣습니다。

### Chat ID 받기

가장 확실한 방법은 자신의 bot token 으로 Telegram `getUpdates` API 를 사용하는 것입니다.

1. bot 과 대화를 시작하고 `/start` 같은 메시지를 보냅니다.
2. `<BOT_TOKEN>` 을 바꿔 아래 URL 을 브라우저에서 엽니다:

```text
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

3. JSON 응답에서 `chat` 객체를 찾습니다.
4. 그 안의 숫자 `id` 값을 복사합니다.
5. 그 값을 `~/.coding-agent-telegram/.env_coding_agent_telegram` 의 `ALLOWED_CHAT_IDS` 에 넣습니다.

참고:

- 개인 채팅의 chat ID 는 보통 양의 정수입니다.
- `getUpdates` 결과가 비어 있으면 bot 에 다시 메시지를 보내고 재시도하세요.

## 📨 지원되는 메시지 유형

현재 이 봇이 받는 메시지:

- 텍스트 메시지
- 사진
- `ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true` 로 설정되어 있고 로컬 Whisper 전제 조건이 설치된 경우의 음성 메시지와 오디오 파일
- Codex 와 Claude Code 세션은 텍스트와 이미지를 지원하며, Copilot 세션은 현재 텍스트만 지원합니다. 어떤 제공자도 비디오는 지원하지 않습니다

## 🤖 Telegram 명령어

<table>
  <tr>
    <td width="332"><code>/start [session_name]</code></td>
    <td>완전히 새로운 작업을 처음부터 시작합니다. 봇이 먼저 세션 이름을 묻고(<b>사용자 지정 세션 이름 사용</b>을 선택해 직접 입력하거나 <b>기본 세션 이름 사용</b> 선택), 이어서 제공자, 프로젝트, 브랜치를 단계별로 안내한 뒤 새 세션을 만듭니다. 프로젝트 버튼은 <code>WORKSPACE_ROOT</code> 바로 아래의 숨김이 아닌 하위 폴더를 페이지로 나누어 보여 줍니다. <code>session_name</code> 을 함께 입력하면 이름 질문은 건너뜁니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/provider</code></td>
    <td>새 세션용 제공자를 선택합니다. 선택 내용은 바꿀 때까지 bot/chat 단위로 저장됩니다.</td>
  </tr>
  <tr>
    <td><code>/model</code></td>
    <td>현재 제공자의 모델 목록에서 활성 세션에 사용할 모델을 선택합니다. 선택한 내용은 해당 세션의 <code>state.json</code> 에 저장되며, 세션을 재개할 때마다 사용됩니다. 새 세션을 시작하면(<code>/new</code>, 새 세션으로 전환하는 <code>/switch</code>, 또는 <code>/compact</code>) 항상 제공자가 설정한 기본 모델로 돌아갑니다.</td>
  </tr>
  <tr>
    <td><code>/model &lt;model_id&gt;</code></td>
    <td>선별된 목록에 없는 특정 모델 id 를 설정합니다. 아직 알려진 선택지가 아니면, bot 이 저장하기 전에 먼저 일회성 read-only 호출로 CLI 를 검증해 해당 id 가 실제로 허용되는지 확인합니다 — CLI 가 거부하면 오류가 채팅에 반환되고 아무것도 저장되지 않습니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/project &lt;project_folder&gt;</code></td>
    <td>현재 프로젝트 폴더를 설정합니다. 폴더가 없으면 앱이 만들고 trusted 로 표시합니다. 이미 존재하지만 아직 untrusted 이면 trust 확인을 요청합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;new_branch&gt;</code></td>
    <td>현재 project에서 branch 를 준비하거나 전환합니다. branch 가 이미 있으면 source candidate 로 취급하고, 없으면 repository 의 default branch 를 source candidate 로 사용합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;origin_branch&gt; &lt;new_branch&gt;</code></td>
    <td><code>&lt;origin_branch&gt;</code> 를 source candidate 로 사용해 branch 를 준비하거나 전환합니다. 두 형식 모두 bot 은 실제로 존재하는 source choice 만 보여줍니다: <code>local/&lt;branch&gt;</code>, <code>origin/&lt;branch&gt;</code>. 하나만 있으면 그것만 보이고, 둘 다 없으면 branch source 가 없다고 알립니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/current</code></td>
    <td>현재 bot/chat 의 활성 세션 을 보여줍니다.</td>
  </tr>
  <tr>
    <td><code>/status</code></td>
    <td>각 provider 의 quota 사용량(5시간/주간 사용률과 초기화 시각)을 보여줍니다. 유료 API 호출은 전혀 발생하지 않습니다: Codex 는 항상 무료 로컬 조회이며, Claude 의 수치는 bot 을 통한 가장 최근의 실제 Claude 사용 내역에서만 재사용되어 "X 전에 확인됨"으로 표시됩니다(OAuth 로 로그인한 Pro/Max 계정만 해당). 두 창은 각각 별도로 추적되므로, 한쪽이 이미 초기화 시각을 지났다면(또는 아직 한 번도 관측되지 않았다면) 다른 쪽에 최신 데이터가 있어도 다음 Claude turn 에서 갱신될 때까지 N/A 로 표시됩니다. Copilot 은 이를 지원하는 API 가 없어 사용 불가로 표시됩니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/new [session_name]</code></td>
    <td>현재 프로젝트에 새 세션을 만듭니다. 이름을 생략하면 실제 세션 ID를 사용합니다. 제공자, 프로젝트, branch 가 없으면 bot 이 필요한 단계를 안내합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch</code></td>
    <td>가장 최근 세션을 최신순으로 보여줍니다. 현재 프로젝트의 bot 관리 세션과 로컬 Codex/Copilot/Claude Code CLI 세션이 함께 표시됩니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch page &lt;number&gt;</code></td>
    <td>저장된 세션의 다른 페이지를 보여줍니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch &lt;session_id&gt;</code></td>
    <td>ID 로 특정 세션으로 전환합니다. 로컬 CLI 세션을 선택하면 bot 이 상태에 가져와 이어서 진행합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/compact</code></td>
    <td>활성 세션에서 새 compact 세션을 만들고 그쪽으로 전환합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/commit &lt;git commands&gt;</code></td>
    <td>활성 세션 project 안에서 검증된 <code>git commit</code> 관련 명령을 실행합니다. <code>ENABLE_COMMIT_COMMAND=true</code> 일 때만 사용할 수 있습니다. 변경성 Git 명령은 trusted project 가 필요합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/diff</code></td>
    <td>활성 세션 project 의 변경된 파일 이름을 추적 중인 파일과 추적되지 않은 파일로 나누어 표시합니다. 추적 중인 파일에는 각 파일의 diff 를 여는 inline 버튼이 함께 표시됩니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/pull</code></td>
    <td>확인 후 활성 세션 브랜치에 대해 <code>origin</code> 에서 Git pull 합니다. 필요하면 기본 브랜치도 함께 새로고칩니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/push</code></td>
    <td>현재 활성 세션 에 대해 <code>origin &lt;branch&gt;</code> 로 Git push 합니다. push 전에 bot 이 확인합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/log</code></td>
    <td>활성 세션 project 의 최근 Git 커밋 5개를 표시합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/reset</code></td>
    <td>local 또는 <code>origin</code> 의 기본/현재 브랜치를 선택한 뒤 <code>git reset --hard</code> 를 확인합니다. remote 대상은 먼저 pull 합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>/abort</code></td>
    <td>현재 project 의 에이전트 실행 을 중단합니다. 대기 중인 queued question 이 있으면 계속할지 묻습니다.</td>
  </tr>
</table>

<h2>⚙️ 환경 변수</h2>

<h3>기본 env 파일 경로:</h3>

<table>
  <tr>
    <td><code>CODING_AGENT_TELEGRAM_ENV_FILE</code></td>
    <td>앱이 특정 env 파일을 사용하도록 지정할 때 사용합니다.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/.env_coding_agent_telegram</code></td>
    <td>기본 env 파일 위치입니다.</td>
  </tr>
  <tr>
    <td><code>./.env_coding_agent_telegram</code></td>
    <td>이 로컬 파일이 이미 존재할 때만 사용됩니다.</td>
  </tr>
</table>

<h3>필수</h3>

<table>
  <tr>
    <td width="332"><code>WORKSPACE_ROOT</code></td>
    <td>프로젝트 디렉터리를 담는 상위 폴더입니다.</td>
  </tr>
  <tr>
    <td width="332"><code>TELEGRAM_BOT_TOKENS</code></td>
    <td>쉼표로 구분된 Telegram bot token 목록입니다.</td>
  </tr>
  <tr>
    <td width="332"><code>ALLOWED_CHAT_IDS</code></td>
    <td>이 bot 사용을 허용할 Telegram 개인 chat ID 목록입니다.</td>
  </tr>
</table>

<h3>일반 설정</h3>

<table>
  <tr>
    <td width="332"><code>APP_LOCALE</code></td>
    <td>공용 bot 메시지와 명령 설명에 사용할 UI locale 입니다. 지원 값: <code>en</code>, <code>de</code>, <code>fr</code>, <code>ja</code>, <code>ko</code>, <code>nl</code>, <code>th</code>, <code>vi</code>, <code>zh-CN</code>, <code>zh-HK</code>, <code>zh-TW</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>DEFAULT_AGENT_PROVIDER</code></td>
    <td>새 세션의 기본 제공자입니다: <code>codex</code>, <code>copilot</code>, 또는 <code>claude</code>. 기본값: <code>codex</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_BIN</code></td>
    <td>Codex CLI 를 실행할 명령입니다. 앱은 <code>.env_coding_agent_telegram</code>를 초기화할 때 로컬에 설치된 Codex 경로를 자동으로 감지합니다. 또는 <code>which codex</code>를 사용하여 경로를 확인할 수 있습니다.</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_BIN</code></td>
    <td>Copilot CLI 를 실행할 명령입니다. 앱은 <code>.env_coding_agent_telegram</code>를 초기화할 때 로컬에 설치된 Copilot 경로를 자동으로 감지합니다. 또는 <code>which copilot</code>를 사용하여 경로를 확인할 수 있습니다.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_BIN</code></td>
    <td>Claude Code CLI 를 실행할 명령입니다. 앱은 <code>.env_coding_agent_telegram</code>를 초기화할 때 로컬에 설치된 Claude 경로를 자동으로 감지합니다. 또는 <code>which claude</code>를 사용하여 경로를 확인할 수 있습니다.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL</code></td>
    <td>선택적 Codex model override 입니다. 비워 두면 Codex CLI 기본 model 을 사용합니다. 예: <code>gpt-5.4</code> <a href="https://developers.openai.com/codex/models" target="_blank">OpenAI Codex/OpenAI models</a></td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL</code></td>
    <td>선택적 Copilot model override 입니다. 비워 두면 Copilot CLI 기본 model 을 사용합니다. 예: <code>gpt-5.4</code>, <code>claude-sonnet-4.6</code> <a href="https://docs.github.com/en/copilot/reference/ai-models/supported-models" target="_blank">GitHub Copilot supported models</a></td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_MODEL</code></td>
    <td>선택적 Claude Code model override 입니다. 비워 두면 Claude Code CLI 기본 model 을 사용합니다. 예: <code>sonnet</code>, <code>opus</code>, <code>haiku</code> <a href="https://code.claude.com/docs/en/model-config" target="_blank">Claude Code model configuration</a></td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL_CHOICES</code></td>
    <td><code>/model</code> 명령이 Codex에 제공하는 쉼표로 구분된 모델 목록입니다. 설정하지 않으면 함께 제공되는 <code>.env.example</code>의 값을 사용합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL_CHOICES</code></td>
    <td><code>/model</code> 명령이 Copilot에 제공하는 쉼표로 구분된 모델 목록입니다. 설정하지 않으면 함께 제공되는 <code>.env.example</code>의 값을 사용합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_MODEL_CHOICES</code></td>
    <td><code>/model</code> 명령이 Claude Code에 제공하는 쉼표로 구분된 모델 목록입니다. 설정하지 않으면 함께 제공되는 <code>.env.example</code>의 값을 사용하며, 템플릿을 사용할 수 없으면 <code>sonnet,opus,fable,haiku</code>를 사용합니다.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_APPROVAL_POLICY</code></td>
    <td>Codex 를 실행할 때마다 전달하는 approval policy 입니다 (<code>-c approval_policy=…</code>). <code>~/.codex/config.toml</code> 의 설정을 덮어씁니다. 기본값: <code>on-request</code>. 이는 Codex 가 sandbox 를 넘어 escalation 을 요청할 수 있게 하며, 승인 여부는 Codex 설정의 <code>approvals_reviewer</code> 가 결정합니다. 이 앱은 approval prompt 를 Telegram 으로 전달하지 않습니다. reviewer 가 설정되어 있지 않으면 승인할 주체가 없으므로 차단된 동작은 여전히 실패합니다. <code>never</code> 는 Codex 가 sandbox 를 넘어서는 권한을 절대 <i>요청</i> 하지 않는다는 뜻이므로, sandbox 가 차단하는 동작은 즉시 실패합니다. 어느 값도 sandbox 제한을 해제하지 <b>않습니다</b>. FAQ 의 <i>"…왜 Telegram 에서는 Codex 가 브랜치 생성…하지 못하나요?"</i> 를 참고하세요.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SANDBOX_MODE</code></td>
    <td>Codex 를 실행할 때마다 전달하는 sandbox mode 입니다 (<code>-c sandbox_mode=…</code>). <code>~/.codex/config.toml</code> 의 설정을 덮어씁니다. <code>read-only</code>, <code>workspace-write</code>, <code>danger-full-access</code> 중 하나입니다. 기본값: <code>workspace-write</code>: 쓰기는 프로젝트 폴더와 임시 폴더 안에서만 허용되며, <code>.git</code> 은 읽기 전용으로 유지되고 네트워크 접근은 꺼져 있습니다. 새 session 을 만들 때는 이 값과 관계없이 항상 <code>read-only</code> 로 실행됩니다.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SKIP_GIT_REPO_CHECK</code></td>
    <td>활성화하면 Codex trusted-repo check 를 항상 건너뜁니다.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_PERMISSION_MODE</code></td>
    <td>Claude Code 에 전달할 permission mode 입니다. 다음 중 하나: <code>default</code>, <code>acceptEdits</code>, <code>plan</code>, <code>auto</code>, <code>dontAsk</code>, <code>bypassPermissions</code>, <code>manual</code>. 기본값: <code>bypassPermissions</code> (대화형 터미널이 없어 prompt 를 승인할 수 없으므로 완전 자동 실행됩니다).</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_ALLOWED_TOOLS</code></td>
    <td>Claude Code 의 permission rule 문법을 사용하는, 쉼표로 구분된 tool allowlist 입니다. 예: <code>Read,Edit,Bash(git *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_DISALLOWED_TOOLS</code></td>
    <td>쉼표로 구분된 Claude Code tool denylist 입니다. 예: <code>Bash(rm *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_COMMIT_COMMAND</code></td>
    <td>Telegram <code>/commit</code> 명령을 활성화합니다. 기본값: <code>false</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>AGENT_HARD_TIMEOUT_SECONDS</code></td>
    <td>단일 에이전트 실행 의 하드 타임아웃입니다. 기본값: <code>0</code> (비활성화).</td>
  </tr>
  <tr>
    <td width="332"><code>LONG_GAP_WARNING_ENABLED</code></td>
    <td>한동안 idle 상태였고 재처리 비용이 클 만큼 context 가 쌓인 session 을 재개하기 전에, provider 의 prompt cache 가 만료되었을 가능성이 높다고 경고하고, 먼저 compact 할지 그대로 진행할지 선택하는 버튼을 보여줍니다. 기본값: <code>true</code>. 아래 FAQ 를 참고하세요.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_LONG_GAP_SECONDS</code></td>
    <td>Claude Code session 에 대해 경고가 발동하기까지의 idle 임계값(초). 기본값: <code>3600</code> (1시간, Claude Code 의 확장 prompt cache 유지 시간에 맞춤).</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_LONG_GAP_SECONDS</code></td>
    <td>Codex session 에 대해 경고가 발동하기까지의 idle 임계값(초). 기본값: <code>3600</code> (1시간, Claude 와 동일. OpenAI 는 Codex 의 idle 기반 cache 만료 시간을 문서화하지 않았고, Codex 자체 cache 도 대체로 Claude 보다 더 짧게 유지되는 경우가 많아 Claude 의 임계값에 맞춰도 정확도 손실이 없습니다. size gate 와 결합해 작은 session 은 경고하지 않도록 합니다).</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_LONG_GAP_SECONDS</code></td>
    <td>Copilot session 에 대해 경고가 발동하기까지의 idle 임계값(초). 기본값: <code>0</code> (비활성화). GitHub 공식 문서에 따르면 Copilot CLI 에는 inactivity timeout 이 없고, 이미 자체적으로(사용률 약 80~95% 지점에서) context 를 native 하게 auto-compact 합니다. 여기에는 경고할 idle 관련 위험이 없으므로, 존재하지 않는 API 를 가정하는 대신 Copilot 자체 메커니즘에 맡깁니다. 그래도 Copilot 에 idle 기반 알림을 원한다면 양수 값을 설정하세요.</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_TEXT_FILE_MAX_BYTES</code></td>
    <td>실행별 diff 스냅샷을 만들 때 bot 이 텍스트로 읽을 최대 파일 크기입니다. 기본값: <code>200000</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>MAX_TELEGRAM_MESSAGE_LENGTH</code></td>
    <td>응답을 분할하기 전 최대 메시지 크기입니다. 기본값: <code>3000</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SENSITIVE_DIFF_FILTER</code></td>
    <td>민감한 파일의 diff 를 숨깁니다. 기본값: <code>true</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SECRET_SCRUB_FILTER</code></td>
    <td>tokens, keys, <code>.env</code> 값, certificates 등 비밀스러운 출력을 Telegram 으로 보내기 전에 마스킹합니다. 기본값: <code>true</code> (강력 권장).</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_INCLUDE_PATH_GLOBS</code></td>
    <td>일치하는 경로를 diff 에 강제로 포함합니다. 예: <code>.github/*,.profile.test,.profile.prod</code></td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_EXCLUDE_PATH_GLOBS</code></td>
    <td>패키지 기본값 위에 추가 diff 제외 규칙을 더합니다. 예: <code>.*,personal/*,sensitive*.txt</code> 참고: <code>.*</code> 는 숨김 디렉터리 안 파일을 포함한 숨김 경로 에도 매칭됩니다.</td>
  </tr>
</table>


<h3>음성 텍스트 변환</h3>

<table>
  <tr>
    <td width="332"><code>ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT</code></td>
    <td>기본값: <code>false</code>. <code>true</code>이면 음성 메시지와 오디오 파일 인식을 활성화합니다. 시스템은 필요한 바이너리나 라이브러리를 확인하고, 누락된 경우 설치를 안내합니다.</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_MODEL</code></td>
    <td>Whisper STT에 사용할 모델입니다. 기본값: <code>base</code><br />사용 가능한 모델: <code>tiny</code> 약 <code>72 MB</code>, <code>base</code> 약 <code>139 MB</code>, <code>large-v3-turbo</code> 약 <code>1.5 GB</code><br />모델은 첫 음성 메시지 전송 시 자동으로 다운로드됩니다. 일반적인 사용에는 <code>base</code>를 권장합니다. 더 나은 정확도와 품질이 필요하면 <code>turbo</code>를 시도할 수 있습니다.</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_TIMEOUT_SECONDS</code></td>
    <td>기본값: <code>120</code>. STT 프로세스 제한 시간입니다. 보통은 충분히 빠르지만 <code>turbo</code>를 선택하면 첫 음성 메시지에서 모델 다운로드로 인해 인터넷 속도에 따라 제한 시간을 초과할 수 있습니다.</td>
  </tr>
</table>

<h3>상태와 로그</h3>

<table>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json</code></td>
    <td>세션 상태의 기본 파일입니다.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json.bak</code></td>
    <td>상태 백업 파일입니다.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/logs</code></td>
    <td>로그 디렉터리입니다.</td>
  </tr>
</table>

예시:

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

## 🧠 세션 관리

세션은 다음 범위로 구분됩니다:

- Telegram bot
- Telegram chat

따라서 같은 Telegram 계정이라도 여러 bot 을 사용하면서 세션이 섞이지 않게 운영할 수 있습니다.

예시:

- Bot A + 내 chat -> backend 작업
- Bot B + 내 chat -> frontend 작업
- Bot C + 내 chat -> infra 작업

활성 세션 은 다음에도 연결됩니다:

- 프로젝트 폴더
- 제공자
- 가능할 경우 branch 이름

<details>
<summary><b>각 세션에 저장되는 내용</b></summary>

- 세션 이름
- 프로젝트 폴더
- branch 이름
- 제공자
- timestamps
- 해당 bot/chat 범위의 활성 세션 선택
</details>

### 🔓 워크스페이스 동시 실행 잠금

동시에 실행될 수 있는 에이전트 실행 은 **프로젝트 폴더** 당 하나뿐입니다. 어떤 chat 이나 Telegram bot 이 시작했는지는 관계없습니다.

- **프로젝트가 사용 중**: 그 workspace 에 이미 에이전트 실행 이 있는 상태
- **에이전트가 사용 중**: 그 하나의 run 이 현재 요청을 아직 처리 중인 상태

두 agent 가 같은 workspace 에 동시에 쓰지 않도록 bot 이 이 제한을 강제합니다. 충돌하는 수정과 데이터 손상 가능성을 줄이기 위함입니다.

같은 project 에서 이미 agent 가 실행 중이면 bot 은 즉시 다음과 같이 응답합니다:

> ⏳ 이 project 에서는 이미 agent 가 실행 중입니다. 끝날 때까지 기다려 주세요.

lock 은 디스크가 아니라 메모리에만 유지되므로 agent 가 끝나거나 실패하거나 server 가 재시작되면 자동으로 해제됩니다.

### Claude의 질문

Claude는 구조화된 `AskUserQuestion` 요청으로 Telegram에 선택지를 표시하며, 여러 질문과 복수 선택을 지원합니다. 답변을 선택한 후 **답변 제출**을 누르거나 답변 또는 새 질문을 입력하세요. 입력한 텍스트는 대기 중인 요청 뒤에 큐로 쌓이지 않고, 답변을 기다리는 Claude 요청에 즉시 전달됩니다. 취소하면 질문을 닫고, `/abort`는 실행을 중단합니다. 요청이 끝나거나 봇이 재시작되면 버튼은 만료됩니다.

Claude의 일반 문장이나 번호가 붙은 목록은 버튼을 생성하지 않습니다. Codex와 Copilot은 기존의 텍스트 기반 답변 바로가기를 유지합니다. 이 버튼은 선택 사항이며, 직접 입력한 후속 질문을 차단하지 않습니다.

이 기능은 Agent SDK에서도 사용하는 Claude CLI의 양방향 `stream-json` 제어 프로토콜을 사용합니다. SDK 의존성을 추가하거나 Python 버전 요구 사항을 변경하지 않습니다. 연결 핸드셰이크는 Claude Code 2.1.284에서 확인했습니다. Claude Code를 최신 상태로 유지하세요. `dontAsk`를 설정하거나 `AskUserQuestion`을 금지하면 구조화된 질문이 비활성화됩니다. 봇은 이러한 권한 설정을 덮어쓰지 않습니다.

### 💬 Queued questions

현재 project 에 이미 에이전트 실행 이 있으면, 이후의 텍스트 메시지는 거절되지 않고 queue 됩니다.

- 새 질문은 디스크의 queued-questions file 에 추가됩니다
- 현재 agent 는 이전 요청을 계속 처리합니다
- run 이 정상적으로 끝나면 bot 이 대기 중인 질문 를 자동으로 처리하기 시작합니다

현재 run 이 abort 되었고 대기 중인 질문 가 남아 있으면 자동으로 계속하지 않습니다. 남은 질문을 계속 처리할지, 묶어서 할지, 하나씩 할지를 bot 이 묻습니다.

## ⚠️ Diff (파일 변경)

_각 에이전트 실행 동안 bot 은 project 의 가벼운 실행 전후 스냅샷 도 만들어 변경 파일 요약과 diff 를 Telegram 으로 보낼 수 있게 합니다. 이 스냅샷 은 Codex, Copilot, Claude Code 가 아니라 bot 앱 자체가 만듭니다._

**Snapshot 참고 사항:**

- app 은 run 전후에 프로젝트 디렉터리 를 순회합니다
- 일반 텍스트 파일은 git head diff 보다 run 별 스냅샷 diff 를 우선합니다
- 일반적인 의존성, 캐시, 런타임 디렉터리 도 건너뜁니다
- binary 파일 과 `SNAPSHOT_TEXT_FILE_MAX_BYTES` 보다 큰 파일 은 텍스트로 읽지 않습니다
- 매우 큰 project 에서는 이 추가 스캔으로 I/O 와 memory 부담이 커질 수 있습니다
- 스냅샷 이 파일 을 텍스트로 표현할 수 없으면 가능할 때 `git diff` 로 fallback 합니다
- 큰 파일 이나 비텍스트 파일 은 diff 를 생략하고 짧은 안내로 대체할 수 있습니다

Snapshot 제외 규칙은 패키지 resource 에 있습니다:

- `src/coding_agent_telegram/resources/snapshot_excluded_dir_names.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_dir_globs.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_file_globs.txt`

설치된 패키지 를 수정하지 않고 환경 파일 에서 기본값을 덮어쓸 수 있습니다:

- `SNAPSHOT_INCLUDE_PATH_GLOBS`
  일치하는 path 를 diff 에 강제로 포함합니다.
  예: `.github/*,.profile.test,.profile.prod`

- `SNAPSHOT_EXCLUDE_PATH_GLOBS`
  패키지 기본값 위에 추가 diff 제외를 더합니다.
  예: `.*,personal/*,sensitive*.txt`
  참고: `.*` 는 숨김 디렉터리 안의 파일을 포함한 숨김 경로 와도 일치합니다.

include 와 exclude 가 모두 맞으면 include 가 우선합니다.

## 🌿 Branch 동작

bot 은 project 와 branch 를 하나의 묶음으로 다룹니다.

- project 를 선택해도 관련 없는 branch 를 조용히 선택하지 않습니다
- branch 가 필요하면 bot 이 직접 선택을 요청합니다
- 세션 관련 메시지에서 branch 정보를 보여줄 때는 프로젝트와 branch 를 함께 표시합니다

branch 를 만들거나 바꿀 때 bot 은 source 를 명시적으로 안내합니다:

- <code>local/&lt;branch&gt;</code>: local branch 를 source 로 사용
- <code>origin/&lt;branch&gt;</code>: remote branch 에서 먼저 업데이트한 뒤 전환

저장된 세션 branch 와 현재 repository branch 가 다르면 bot 은 그대로 진행하지 않습니다. 어떤 branch 를 쓸지 물어봅니다:

- 저장된 세션 branch 사용
- 현재 repository branch 사용

원하는 source branch 가 없으면 raw Git error 대신 default branch 와 current branch 를 기반으로 fallback source 를 제안합니다.

## 🔐 Git trust 동작

- 기존 folder 는 `CODEX_SKIP_GIT_REPO_CHECK` 를 따릅니다
- `/project <name>` 로 만든 folder 는 이 app 이 trusted 로 표시합니다
- `/project <name>` 로 선택한 기존 folder 는 Telegram prompt 에서 trust 를 확인하기 전까지 untrusted 로 남습니다
- 따라서 새로 만든 프로젝트 폴더 는 바로 사용할 수 있습니다
- `/commit` 은 `ENABLE_COMMIT_COMMAND` 로 완전히 비활성화할 수 있습니다
- 변경을 일으키는 `/commit` 작업은 trusted project 에서만 허용됩니다

## 🪵 로그

log 는 **stdout 과 회전하는 로그 파일 양쪽**에 기록됩니다:

- `~/.coding-agent-telegram/logs` (10 MB 에서 회전, 3개 백업 유지)

> **참고:** terminal 을 보면서 동시에 로그 파일 을 tail 하면 각 메시지가 두 번 보입니다. 정상 동작입니다. 둘 중 하나만 보세요.

<details>
<summary><b>자주 기록되는 이벤트</b></summary>

- bot 시작과 polling 시작
- project 선택
- 세션 생성
- 세션 전환
- 활성 세션 표시
- 일반 run 실행 (잘린 prompt 가 포함된 audit log line 포함)
- resume 실패 후 세션 교체
- warning 과 runtime error
</details>

## 🗂️ 프로젝트 구조

- `src/coding_agent_telegram/`
  메인 애플리케이션 코드

- `tests/`
  테스트 스위트

- `startup.sh`
  로컬 bootstrap / 시작 진입점

- `src/coding_agent_telegram/resources/.env.example`
  repo 시작과 package 설치에서 모두 사용하는 canonical environment template

- `pyproject.toml`
  패키징 및 의존성 설정

## 📦 릴리스 버전 규칙

package version 은 Git tag 에서 파생됩니다.

- TestPyPI/testing: `v2026.3.26.dev1`
- PyPI prerelease: `v2026.3.26rc1`
- PyPI stable: `v2026.3.26`

## ❓ FAQ / 문제 해결

<details>
<summary><b>터미널의 <code>codex</code> 에서는 되는데, 왜 Telegram 에서는 Codex 가 브랜치 생성, 커밋, Gradle/SwiftPM 실행을 하지 못하나요?</b></summary>

sandbox 자체는 같지만, 이 앱은 Codex 를 고정된 policy 로 실행하기 때문에 실제로는 터미널보다 더 엄격하게 동작합니다.

이 앱은 Codex 를 실행할 때마다 `-c approval_policy=$CODEX_APPROVAL_POLICY -c sandbox_mode=$CODEX_SANDBOX_MODE` 를 전달하며, 이 값은 `~/.codex/config.toml` 의 설정을 **덮어씁니다**. 기본값은 `on-request` 와 `workspace-write` 입니다.

**`workspace-write` 에서 허용되는 것**

| | 허용 여부 |
|---|---|
| 모든 파일 읽기 | 예 |
| 프로젝트 폴더, `/tmp`, `$TMPDIR` 안에 쓰기 | 예 |
| 프로젝트의 `.git` 에 쓰기 (브랜치 생성, 커밋, `git worktree add`) | **아니요**, `.git` 은 읽기 전용 |
| 프로젝트의 `.codex`, `.agents` 에 쓰기 | 아니요 |
| 홈 폴더 아래 어디든 쓰기 (예: `~/.gradle`, `~/Library/Caches`, `~/.cache`, `~/.pyenv/shims`) | 아니요 |
| 로컬 소켓을 포함한 네트워크 접근 | 아니요 |

**`never` 의 의미**

`never` 는 "절대 차단되지 않는다"는 뜻이 **아닙니다**. Codex 가 sandbox 가 허용하는 것 이상을 *요청* 하는 것이 절대 허용되지 않는다는 뜻입니다. 그래서 차단된 동작은 모두 즉시 실패합니다. Codex session 에서 흔히 보이는 증상:

- Codex 가 `.git` 에 읽기 전용 권한만 있어서 브랜치를 만들거나 커밋할 수 없다고 말함
- Gradle: `Could not create service of type FileLockContentionHandler … java.net.SocketException: Operation not permitted`
- SwiftPM: `… is not accessible or not writable, disabling user-level cache features` 다음에 `unable to open output file '~/.cache/clang/ModuleCache/…'`
- `pyenv: cannot rehash: ~/.pyenv/shims isn't writable`

**터미널에서는 왜 이런 문제가 없나요**

대화형 `codex` session 도 보통 같은 `workspace-write` sandbox 로 실행되지만, `approval_policy=on-request` 를 사용합니다. 명령에 더 많은 권한(`.git` 쓰기, 다운로드, 프로젝트 밖의 cache 등)이 필요하면 Codex 는 escalation request 와 함께 그 명령을 다시 실행합니다. `~/.codex/config.toml` 에 자동 reviewer 가 설정되어 있다면(예: `approvals_reviewer = "guardian_subagent"`), 그 reviewer 가 request 를 승인하거나 거부하므로 prompt 가 전혀 보이지 않습니다. 즉 터미널은 실제로 sandbox 를 *넘어서* 동작하고 있으며, 단지 조용히 그렇게 할 뿐입니다. `never` 에서는 이 경로 자체가 존재하지 않습니다. 기본값인 `on-request` 에서는 경로가 존재하지만 reviewer 가 설정되어 있을 때만 동작합니다.

**설정 선택하기**

| `CODEX_APPROVAL_POLICY` + `CODEX_SANDBOX_MODE` | Telegram 의 prompt | sandbox 를 넘어설 수 있나요? |
|---|---|---|
| `never` + `workspace-write` | 없음 | 아니요. 차단된 동작은 실패합니다. |
| `on-request` + `workspace-write` (기본값) | 없음 (이 앱은 prompt 를 전달하지 않음) | Codex 설정에 request 를 승인하는 `approvals_reviewer` 가 있을 때만 가능합니다. 없다면 아무도 승인할 수 없으므로 승인되지 않는 것으로 보면 됩니다. |
| `never` + `danger-full-access` | 없음 | sandbox 가 없습니다. Codex 는 사용자 계정이 할 수 있는 모든 것을 할 수 있습니다. |

`on-request` (기본값) 는 `never` 보다 Codex 의 권한을 줄이는 것이 아니라 *늘립니다*: sandbox 는 같고, reviewer 가 동의하면 sandbox 밖으로 나갈 수 있는 길이 추가됩니다. 차단된 동작이 escalation 을 요청하지 않고 즉시 실패하길 원하면 `never` 를 선택하세요. bot 이 터미널과 똑같이 동작하길 원하고 이미 터미널에서 자동 reviewer 를 사용하고 있다면 `on-request` 를 유지하세요. `danger-full-access` 는 완전히 신뢰하는 프로젝트와 prompt 에만 사용하세요.

**session 에서 무슨 일이 있었는지 확인하기**

Codex session 로그는 `~/.codex/sessions/YYYY/MM/DD/rollout-*-<session-id>.jsonl` 에 있습니다. sandbox 거부를 찾으려면 파일에서 `Operation not permitted` 또는 `not writable` 을, escalation request 를 찾으려면 `require_escalated` 를 검색하세요. `turn_context` 항목에는 해당 turn 이 실제로 사용한 `approval_policy` 와 sandbox 가 기록되어 있습니다.
</details>

<details>
<summary><b>일반 터미널에서 <code>claude --resume</code> 를 실행하면 왜 Telegram 에서 만든 session 이 보이지 않나요?</b></summary>

이는 Claude Code CLI 의 정상적인 동작이며, 이 앱의 버그가 아닙니다.

이 bot 이 만드는 session 은 Claude Code 의 headless `-p`/print 모드를 통해 실행됩니다. Claude Code 는 이렇게 시작된 session 을 transcript 에 `entrypoint: "sdk-cli"` 로 표시합니다. 반면 터미널에서 직접 `claude` 를 입력해 시작한 session 은 `entrypoint: "cli"` 로 표시됩니다. session ID 없이 실행하는 대화형 `claude --resume` picker 는 `cli` entrypoint session 만 나열합니다 — headless/SDK 기반 실행은 손으로 이어갈 대화가 아니라 자동화 출력으로 취급되어 의도적으로 숨겨집니다.

session 데이터 자체가 사라지거나 다른 것은 아닙니다. `~/.claude/projects/<encoded-project-path>/<session-id>.jsonl` 에 저장된 완전히 정상적인, 재개 가능한 Claude Code session 입니다. ID 만 있으면 바로 재개할 수 있습니다.

```bash
claude --resume <session-id>
```

이 앱이 native picker 에 의존하지 않고 자체 session discovery(`/switch` 가 사용)를 갖춘 이유가 바로 이것입니다 — JSONL 파일을 직접 스캔해 project 경로로 매칭하므로, 단순한 `claude --resume` 에는 절대 나타나지 않아도 Telegram 에서 만든 session 은 여기에 표시됩니다.

Codex 와 Copilot 은 자체 resume/list 명령에서 이런 대화형 vs headless 구분을 하지 않기 때문에, 이 provider 들의 session 은 일반 터미널에서도 정상적으로 계속 보입니다.
</details>

<details>
<summary><b>이 앱이 Claude Code 터미널을 직접 쓰는 것보다 token 을 더 많이 쓰나요?</b></summary>

호출당 근본적인 overhead 차이 때문은 아닙니다 — headless(`-p`)와 대화형 Claude Code 는 동일한 하위 프로토콜과 동일한 과금 체계를 사용합니다. 하지만 실제로는 24시간 Telegram 사용이 일반적인 터미널 사용보다 눈에 띄게 많은 token 을 소모할 수 있는데, 서로 겹치는 두 가지 이유 때문입니다.

- **session 이 제한 없이 커질 수 있습니다.** bot 이 같은 session 을 몇 시간, 며칠에 걸쳐 편리하게 계속 재개하기 때문에, 한 번도 rotate 하지 않으면 session 이 수백 turn·수 메가바이트의 transcript 를 쌓을 수 있습니다. 대화형 터미널에서는 작업을 끝내고 다음번엔 새로 시작하는 경우가 더 자연스러워 context 가 작게 유지되는 경향이 있습니다.
- **Telegram 메시지 사이의 idle 간격이 prompt cache 를 만료시킵니다.** Claude 의 prompt cache 는 TTL 이 짧습니다. 그 window 안에 답장하면 이후 turn 은 저렴한 cache read 로 처리됩니다. 간격이 길면(예: 잠들었다가 다음 날 아침에 답장하는 경우), 다음 메시지를 보낼 때 지금까지 쌓인 context *전체* 를 훨씬 비싼 cache write 로 처음부터 다시 처리해야 하며, 이 비용은 그 시점까지 session 이 얼마나 커졌는지에 비례해 늘어납니다. 그래서 "피크" 시간대 이전이라도 그날의 첫 메시지를 보내는 순간 사용량이 급증할 수 있습니다.

**완화 방법:** session 을 무기한 계속 돌리기보다, 특히 오래 idle 상태였던 것을 발견했다면 오래 유지되는 session 에 주기적으로 `/compact`(이 앱이 Telegram 명령으로 지원)를 실행하세요. 관련 없는 작업에 새 `/new` session 을 시작하는 것도 context — 그리고 비용 — 를 억제하는 데 도움이 됩니다.

이 앱은 이제 이를 자동으로도 수행하며, provider 별로 두 가지 신호를 결합해 실제로 문제가 될 때만 방해합니다: idle 시간 임계값(`CLAUDE_LONG_GAP_SECONDS` / `CODEX_LONG_GAP_SECONDS` / `COPILOT_LONG_GAP_SECONDS`)과 session 이 이미 쌓아온 context 양(작고 저렴한 session 은 오래 idle 이었더라도 경고를 건너뜁니다 — 처음부터 다시 처리해도 별 비용이 안 들기 때문)입니다. 기본값은 Claude Code 와 Codex 모두 1시간입니다 — Claude 의 수치는 실제 근거가 있고(위 참고), OpenAI 는 Codex 에 대해 문서화하지 않았지만 Codex 자체 cache 도 대체로 Claude 보다 더 짧게 유지되는 경우가 많아 Claude 의 임계값에 맞춰도 정확도 손실 없이 방해만 줄어듭니다(이제 size gate 와 결합되어 더욱 그렇습니다). Copilot 은 기본적으로 비활성화되어 있는데, [GitHub 공식 문서](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management)에 따르면 Copilot CLI 에는 inactivity timeout 이 전혀 없고 이미 자체적으로(사용률 약 80~95%에서) context 를 native 하게 auto-compact 하기 때문입니다 — 여기엔 idle 관련으로 경고할 것이 없으므로, 직접 만들어내는 대신 Copilot 자체 메커니즘에 맡깁니다. 그래도 Copilot 에 idle 기반 알림을 원한다면 `COPILOT_LONG_GAP_SECONDS` 를 양수로 설정하세요.

임계값과 size gate 를 모두 충족하면, 메시지를 보류하고 다음과 같이 묻습니다.

> ⏳ 이 session 은 {gap} 동안 idle 상태였습니다. 지금 재개하면 대화 전체를 처음부터 다시 처리할 가능성이 높아(provider 의 응답 cache 가 만료되었을 가능성이 큼) 평소보다 훨씬 많은 token 을 소모할 수 있습니다. compact 역시 요약을 작성하기 위해 현재 컨텍스트를 한 번 다시 처리하므로, 이 session 이 이미 큰 경우 마찬가지로 많은 token 을 소모할 수 있습니다. 새 session 으로 전환하면 이 재처리를 완전히 건너뛸 수 있지만, 대신 이 대화에 대한 기억 없이 새로 시작합니다. 새 session 으로 전환할까요, 먼저 compact 할까요, 아니면 그대로 진행할까요?
>
> [🆕 새 session 으로 전환]
> [🔄 먼저 compact]
> [⚠️ 그대로 진행]

`/compact` 자체도 이 비용에서 자유롭지 않다는 점에 유의하세요: 현재의 (아마도 식어버린) session 을 재개해서 스스로를 요약해 달라고 요청하는 방식으로 동작하므로, 그냥 답장하는 것과 동일한 1회성 전체 transcript 재처리 비용을 여전히 지불합니다 — 다만 결과 session 이 작게 시작되므로, 매 턴마다가 아니라 한 번만 그 비용을 지불하게 될 뿐입니다. **새 session 으로 전환** 은 이 재처리를 완전히 피할 수 있는 유일한 선택지입니다: 이전 session 을 한 번도 재개하지 않고 그 컨텍스트를 그대로 버린 뒤 완전히 새로 시작하며, 그 대가로 컨텍스트를 요약으로 압축하는 대신 완전히 잃게 됩니다.

**새 session 으로 전환** 을 선택하면 완전히 새로운 빈 session 을 시작하고 그곳에서 메시지를 이어서 진행합니다 — 이름은 기존 session 이름에 증가하는 `-newN` 접미사를 붙인 형태(예: `fix-bug` → `fix-bug-new1` → 다시 전환하면 `fix-bug-new2`)이므로 `/switch` 에서도 원본과 구분할 수 있습니다. **먼저 compact** 를 선택하면 session 을 요약하고 그 요약으로 새 session 을 시작한 뒤, 새 session 에서 메시지를 이어서 진행합니다 — 비슷하게 이름이 붙지만 `-resumeN` 접미사를 사용합니다(예: `fix-bug` → `fix-bug-resume1` → 다음 compaction 에서 `fix-bug-resume2`). **그대로 진행** 을 선택하면 기존 session 에서 평소처럼 계속 진행합니다. 전체 검사는 `LONG_GAP_WARNING_ENABLED=false` 로 비활성화할 수 있습니다.
</details>

<details>
<summary><b>Claude 세션이 갑자기 "Failed to authenticate: OAuth session expired and could not be refreshed" 로 실패합니다</b></summary>

이 문제는 `claude auth status` 가 로그인되어 있다고 알려주는 상태에서도, 심지어 다시 로그인한 직후에도 발생할 수 있습니다. Claude Code 가 평소에 사용하는 대화형 OAuth 세션은 실제 로그인 자체는 문제가 없더라도, 이 봇이 세션을 생성하는 방식인 headless·분리된 subprocess 방식에서만 특정적으로 작동을 멈출 수 있습니다 — 이는 Claude Code CLI 자동 업데이트 이후에 관찰된 적이 있으며, 간헐적으로 발생할 수도 있습니다.

사용자가 `/new`, 재개된 세션, 또는 아무 메시지로든 실시간으로 이 문제를 겪으면, 봇은 이 특정 실패를 인식하고 원본 CLI 오류 대신 해결 안내를 즉시 답장합니다.

**해결하려면**, 이 봇을 실행 중인 호스트에서:

1. `claude setup-token` 을 실행하고 열린 브라우저에서 접근을 승인하세요. **실제 토큰은 그 후 터미널에 출력됩니다 (`sk-ant-oat01-` 로 시작), 브라우저에는 표시되지 않습니다** — 터미널이 아니라 브라우저 페이지에서 무언가를 복사하는 건 흔한 실수이며 그렇게 하면 작동하지 않습니다. 이렇게 하면 장기간(약 1년) 유효한 인증 토큰이 생성됩니다. 이는 headless/자동화 용도를 위한 Anthropic 자체 지원 메커니즘(GitHub Actions 에서 쓰이는 것과 동일)으로, 대화형 OAuth 세션과 달리 분리된 백그라운드 프로세스에서 Keychain/세션 갱신이 동작하는지에 의존하지 않습니다. 따라서 한 번 설정하면 만료될 때까지는 다시 손댈 필요가 없을 것으로 예상됩니다.
2. 출력된 토큰을 복사한 뒤, 이 앱을 실행하는 방식에 맞는 명령으로 저장하세요 — 봇 자체의 답장이 알맞은 것을 자동으로 골라주지만, 참고로:
   - `pip` 또는 한 줄 `install.sh` 로 설치한 경우 (Quick Start 방법 A/B): `coding-agent-telegram claude-auth <token>`
   - clone한 저장소에서 `./startup.sh` 로 실행하는 경우 (Quick Start 방법 C): `./startup.sh claude-auth <token>`

   두 명령 모두 토큰을 env 파일에 `CLAUDE_CODE_OAUTH_TOKEN` 으로 저장하고, 즉시 Claude 인증을 다시 확인하므로, 무작정 재시작해서 결과를 기다리는 대신 바로 성공/실패를 알 수 있습니다.
3. 실행 중인 프로세스가 변경 사항을 반영하도록 봇을 재시작하세요.

명령을 사용하지 않고, env 파일(`.env_coding_agent_telegram`)에 직접 `CLAUDE_CODE_OAUTH_TOKEN=<token>` 을 설정할 수도 있습니다 — 위 두 명령은 바로 그 작업에 검증까지 더한 편의 래퍼일 뿐입니다.
</details>

## 📌 참고

- 이 프로젝트는 자기 머신에서 agent 를 로컬로 실행하는 사용자를 위해 설계되었습니다.
- Telegram bot 은 제어 인터페이스이지 실제 실행 환경은 아닙니다.
- 여러 bot 을 사용해도 하나의 server process 로 모두 관리할 수 있습니다.
