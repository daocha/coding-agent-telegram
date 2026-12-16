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
  <p><strong>Nhẹ, nhiều bot, nhiều phiên, đa nhiệm, AI Coding Agent chạy 24/7</strong></p>
  <p>Điều khiển AI Coding Agent cục bộ của bạn từ bất kỳ đâu bằng Telegram.</p>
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

   ## ✨ Vì sao nên dùng
  - ✅ Nhẹ: không cần framework nặng, minh bạch hoàn toàn
  - ✅ Nhiều bot: nhiều cuộc chat, nhiều phiên
  - ✅ Dùng Telegram để điều khiển Codex / Copilot / Claude Code CLI
  - ✅ Dễ xem câu trả lời và các tệp đã thay đổi trong code block
  - ✅ Có thể xếp hàng câu hỏi tiếp theo khi agent đang làm việc
  - ✅ Chấp nhận tin nhắn ✏️ văn bản, 🌄 hình ảnh và 🎙️ thoại

   ## 🔁 Chuyển thiết bị/phiên liền mạch

  Bắt đầu một phiên trên Telegram rồi tiếp tục đúng phiên Codex/Copilot/Claude Code CLI đó trên máy tính sau mà không cần thao tác rườm rà. Với `/switch`, bạn cũng có thể chuyển qua lại mượt mà giữa Telegram và command line.
  
  - Dùng `/switch` để tiếp tục một phiên cục bộ
  - Hỗ trợ cả các phiên lịch sử

   ## 🛠️ Luồng làm việc cục bộ điển hình
   ```bash
   coding-agent-telegram # hoặc chạy ./startup.sh
   ```

   ##### Trong Telegram:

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

→ Cài đặt bằng một dòng lệnh: 
```
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

<table>
   <tr>
   <td width="65%" valign="top">

   ## 🔐 Bảo mật

- Danh sách trắng cho chat riêng qua `ALLOWED_CHAT_IDS`
- Chỉ cho phép một agent hoạt động trên mỗi project để giảm xung đột ghi
- Ẩn diff của các tệp nhạy cảm
- API keys, tokens, giá trị `.env`, certificates, SSH keys và các đầu ra mang tính bí mật sẽ được che trước khi gửi lại Telegram
- Dữ liệu runtime của app nằm dưới `~/.coding-agent-telegram`
- Các thư mục có sẵn có thể yêu cầu xác nhận trust trước khi chạy Git operation có thay đổi
- Máy chủ không thực hiện các lời gọi ra ngoài một cách ẩn. Bạn giữ toàn quyền kiểm soát.
- Mặc định chạy Codex bên trong sandbox của nó (`workspace-write`), nên bạn không cần cấp `danger-full-access`. Sandbox chặn ghi vào `.git`, truy cập mạng và ghi ra ngoài project; xem FAQ để hiểu điều đó nghĩa là gì và cách thay đổi
- Tích hợp Claude Code hỗ trợ các chế độ phân quyền có thể cấu hình và danh sách tool allow/deny
   </td>
   <td width="35%" valign="top">

   ## ✅ Yêu cầu

Trước khi khởi động server, hãy chuẩn bị:

- Python 3.9 trở lên
- Telegram bot token tạo từ _@BotFather_
- Telegram chat ID của bạn
- Codex CLI và/hoặc Copilot CLI và/hoặc Claude Code CLI đã được cài cục bộ
- [Cài Codex CLI](https://developers.openai.com/codex/cli) / [Cài Copilot CLI](https://github.com/features/copilot/cli) / [Cài Claude Code CLI](https://code.claude.com/docs/en/quickstart)
- [Tùy chọn] Whisper, ffmpeg
   </td>
   </tr>
</table>

## 🦞 Vì sao tôi cần cái này nếu đã có Openclaw?
Openclaw cung cấp bộ tính năng rất đầy đủ và đã có sẵn agent loop tích hợp tên là Pi-Agent. Nó khá toàn diện và phù hợp với nhiều use case đa dạng hơn. Tôi cũng là người thích Openclaw và từng code với Openclaw. Tuy vậy, riêng cho coding thì đây không phải lúc nào cũng là lựa chọn tốt nhất vì system prompt tích hợp khá lớn và context đi kèm nhiều hơn. Claude Code / Codex / Copilot vẫn thường hiệu quả hơn, chính xác hơn, ít bị phân tán hơn và trực tiếp hơn cho việc coding. Dự án này được giữ rất đơn giản, chỉ tích hợp Codex / Copilot / Claude Code CLI. Nghĩa là bạn giao việc trực tiếp cho Codex / Copilot / Claude Code.

## 🆚 Tại sao tôi cần coding-agent-telegram nếu đã có Claude Code + Telegram Plugin?

| Tính năng | Claude Code + Telegram Plugin chính thức | coding-agent-telegram (hỗ trợ Claude) |
|-----------|------------------------------------------|---------------------------------------|
| Trò chuyện với AI qua Telegram | ✅ | ✅ |
| Chỉnh sửa mã nguồn cục bộ và chạy lệnh | ✅ | ✅ |
| Yêu cầu một phiên CLI đang chạy sẵn | **Có** | **Không** (tự động khởi động hoặc tiếp tục phiên làm việc) |
| Hỗ trợ nhiều nhà cung cấp AI | ❌ Chỉ Claude | ✅ Claude Code, Codex CLI, GitHub Copilot CLI |
| Quản lý dự án từ Telegram | ❌ | ✅ `/project` |
| Quản lý nhánh (branch) từ Telegram | Thực hiện bằng lệnh Git thủ công | ✅ Quy trình `/branch` |
| Tạo và chuyển đổi giữa các phiên | Chỉ giới hạn ở phiên Claude đang hoạt động | ✅ `/new`, `/switch`, `/current`, `/compact` |
| Tiếp tục các phiên CLI cục bộ đã có | ❌ | ✅ |
| Duy trì phiên làm việc trên nhiều thiết bị | Hạn chế | ✅ |
| Ngăn nhiều tác nhân chỉnh sửa cùng một workspace | ❌ | ✅ Ngăn nhiều agent chỉnh sửa cùng một dự án đồng thời |
| Hàng đợi tác vụ khi agent đang bận | ❌ | ✅ |
| Snapshot và diff hệ thống tệp độc lập | ❌ | ✅ |
| Xem diff tệp có cấu trúc ngay trên Telegram | ❌ | ✅ |
| Lọc secrets và diff chứa dữ liệu nhạy cảm | ❌ | ✅ |
| Quy trình Git tích hợp (pull / push / commit) | Thủ công | ✅ |
| Hỗ trợ nhiều bot | Cần chạy nhiều instance | ✅ Được quản lý bởi một máy chủ duy nhất |
| Quản lý trạng thái theo từng dự án | ❌ | ✅ |
| Kiến trúc độc lập với nhà cung cấp | ❌ | ✅ |

> **Điểm khác biệt chính**
>
> Telegram Plugin chính thức của Claude Code kết nối Telegram với **một phiên Claude Code đang chạy**.
>
> **coding-agent-telegram** hoạt động như một **Telegram Control Plane**, cho phép quản lý dự án, nhánh, phiên làm việc, quy trình Git và nhiều coding agent (Claude Code, Codex CLI, GitHub Copilot CLI) thông qua một giao diện duy nhất.

### 🏛️ Kiến trúc

#### Claude Code + Telegram Plugin

```text
Telegram
    │
    ▼
Claude Code Channel
    │
    ▼
Một phiên Claude Code đang chạy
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
Dự án • Nhánh • Phiên • Hàng đợi • Git • Diff • Bộ lọc Secrets
```

## 🚀 Bắt đầu nhanh

### Cách A: Script bootstrap một dòng
```bash
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

### Cách B: Cài từ PyPI bằng `pip`
```bash
pip install coding-agent-telegram
coding-agent-telegram
```

Lệnh `coding-agent-telegram` đã cài đặt có cùng watchdog polling như `./startup.sh`: lệnh sẽ khởi động lại bot sau khi bị lỗi hoặc khi heartbeat Telegram quá cũ, đồng thời lùi thời gian thử lại khi DNS hoặc mạng không khả dụng.

### Cách C: Chạy từ repository đã clone
```bash
git clone https://github.com/daocha/coding-agent-telegram
cd coding-agent-telegram
./startup.sh
```

### 🌐 Khởi động bot server
##### Ở lần chạy đầu, app sẽ tạo tệp env và cho bạn biết cần điền trường nào.
##### Sau khi cập nhật tệp env, hãy chạy lại:
```bash
# nếu bạn làm theo Tùy chọn A hoặc Tùy chọn B, hãy chạy
coding-agent-telegram

# nếu bạn làm theo Tùy chọn C, hãy chạy lại lệnh này
./startup.sh
```

## 🎙️ [Tùy chọn] Tính năng chuyển giọng nói thành văn bản: chuẩn bị các điều kiện cần cục bộ của OpenAI-Whisper

Phần này dùng để bật tùy chọn chuyển tin nhắn thoại Telegram thành văn bản bằng Whisper chạy cục bộ. Tệp âm thanh được giới hạn tối đa `20 MB`.

```bash
# nếu bạn cài bằng pip
coding-agent-telegram-stt-install

# nếu bạn chạy từ repository đã clone
./install-stt.sh
```

Thiết lập env được khuyến nghị:

```text
ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true
OPENAI_WHISPER_MODEL=base
OPENAI_WHISPER_TIMEOUT_SECONDS=120
```

Lưu ý:

- Whisper sẽ tự động tải model đã chọn vào `~/.cache/whisper` ở lần dùng đầu tiên.
- Nếu bạn chọn `OPENAI_WHISPER_MODEL=turbo`, lần chuyển giọng nói đầu tiên có khả năng chạm timeout cao hơn khi `large-v3-turbo.pt` vẫn đang được tải.
- Sau khi một tin nhắn thoại được chép lại, bot sẽ gửi lại bản transcript đã nhận dạng vào Telegram trước rồi mới chuyển cho tác nhân. Điều này giúp kiểm tra lỗi nhận dạng dễ hơn.

## 🔑 Thiết lập Telegram

### Lấy Bot Token

1. Mở Telegram và bắt đầu chat với `@BotFather`.
2. Gửi `/newbot`.
3. Làm theo hướng dẫn để chọn:
   - tên hiển thị
   - tên người dùng bot kết thúc bằng `bot`
4. BotFather sẽ trả về một HTTP API token.
5. Đặt token đó vào `TELEGRAM_BOT_TOKENS` trong `~/.coding-agent-telegram/.env_coding_agent_telegram`. 

### Lấy Chat ID

Cách đáng tin cậy nhất là dùng API `getUpdates` của Telegram với chính bot token của bạn.

1. Bắt đầu chat với bot của bạn và gửi một tin nhắn như `/start`.
2. Mở URL này trong trình duyệt và thay `<BOT_TOKEN>`:

```text
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

3. Tìm object `chat` trong JSON trả về.
4. Sao chép trường số `id` trong object đó.
5. Đặt giá trị đó vào `ALLOWED_CHAT_IDS` trong `~/.coding-agent-telegram/.env_coding_agent_telegram`.

Lưu ý:

- Với chat riêng, chat ID thường là số nguyên dương.
- Nếu `getUpdates` trả về rỗng, hãy gửi thêm một tin nhắn cho bot rồi thử lại.

## 📨 Loại tin nhắn được hỗ trợ

Hiện tại bot chấp nhận:

- tin nhắn văn bản
- ảnh
- tin nhắn thoại và tệp âm thanh khi `ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true` và các điều kiện cần cục bộ của Whisper đã được cài đặt
- Codex và Claude Code hỗ trợ văn bản và hình ảnh; Copilot hiện chỉ hỗ trợ văn bản. Video chưa được hỗ trợ bởi bất kỳ nhà cung cấp nào.

## 🤖 Lệnh Telegram

<table>
  <tr>
    <td width="332"><code>/start [session_name]</code></td>
    <td>Bắt đầu một tác vụ hoàn toàn mới từ đầu. Bot trước tiên hỏi tên phiên (<b>dùng tên phiên tùy chỉnh</b> rồi nhập tên, hoặc <b>dùng tên phiên mặc định</b>), sau đó hướng dẫn bạn chọn nhà cung cấp, dự án và nhánh từng bước, cuối cùng tạo phiên mới. Các nút dự án liệt kê những thư mục con trực tiếp, không ẩn của <code>WORKSPACE_ROOT</code>, có phân trang. Nếu bạn truyền <code>session_name</code>, câu hỏi về tên sẽ được bỏ qua.</td>
  </tr>
  <tr>
    <td width="332"><code>/provider</code></td>
    <td>Chọn nhà cung cấp cho các phiên mới. Lựa chọn này được lưu theo từng bot và chat cho đến khi bạn thay đổi.</td>
  </tr>
  <tr>
    <td width="332"><code>/model</code></td>
    <td>Chọn model cho phiên đang hoạt động, từ danh sách model của nhà cung cấp hiện tại. Lựa chọn này được lưu trên phiên đó trong <code>state.json</code> và được dùng mỗi khi phiên được resume. Bắt đầu một phiên mới (<code>/new</code>, <code>/switch</code> sang một phiên mới, hoặc <code>/compact</code>) luôn đặt lại về model mặc định đã cấu hình của nhà cung cấp.</td>
  </tr>
  <tr>
    <td width="332"><code>/model &lt;model_id&gt;</code></td>
    <td>Đặt một model id cụ thể không có trong danh sách được chọn sẵn. Nếu đây chưa phải là một lựa chọn đã biết, bot sẽ thử gọi CLI trước bằng một lệnh gọi chỉ-đọc dùng một lần để xác nhận id đó thực sự được chấp nhận trước khi lưu — nếu CLI từ chối, lỗi sẽ được trả về chat và không có gì được lưu.</td>
  </tr>
  <tr>
    <td width="332"><code>/project &lt;project_folder&gt;</code></td>
    <td>Đặt thư mục project hiện tại. Nếu thư mục chưa tồn tại, app sẽ tạo và đánh dấu là trusted. Nếu đã tồn tại nhưng vẫn untrusted, app sẽ yêu cầu xác nhận trust rõ ràng.</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;new_branch&gt;</code></td>
    <td>Chuẩn bị hoặc chuyển branch cho project hiện tại. Nếu branch đã tồn tại, bot coi branch đó là source candidate. Nếu chưa có, bot dùng default branch của repository làm source candidate.</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;origin_branch&gt; &lt;new_branch&gt;</code></td>
    <td>Chuẩn bị hoặc chuyển branch bằng cách dùng <code>&lt;origin_branch&gt;</code> làm source candidate. Với cả hai dạng, bot chỉ đưa ra các source choice thật sự tồn tại: <code>local/&lt;branch&gt;</code> và <code>origin/&lt;branch&gt;</code>. Nếu chỉ có một lựa chọn thì chỉ hiện lựa chọn đó. Nếu không có lựa chọn nào, bot sẽ báo thiếu branch source.</td>
  </tr>
  <tr>
    <td width="332"><code>/current</code></td>
    <td>Hiển thị phiên hoạt động cho bot và chat hiện tại.</td>
  </tr>
  <tr>
    <td><code>/status</code></td>
    <td>Hiển thị mức sử dụng quota của từng provider: phần trăm sử dụng trong 5 giờ và hàng tuần, kèm thời gian đặt lại. Không bao giờ tạo ra một lệnh gọi API có tính phí: Codex luôn là một truy vấn cục bộ miễn phí, còn số liệu của Claude chỉ được tái sử dụng từ hoạt động Claude thực gần nhất qua bot, hiển thị dạng "quan sát lần cuối X trước" (chỉ áp dụng cho tài khoản Pro/Max đăng nhập qua OAuth). Hai cửa sổ được theo dõi riêng biệt: nếu một cửa sổ đã qua thời gian đặt lại (hoặc chưa từng được quan sát), nó sẽ hiển thị N/A cho đến khi lượt Claude tiếp theo của bạn làm mới nó, ngay cả khi cửa sổ còn lại vẫn có dữ liệu mới. Copilot không có API được hỗ trợ cho việc này nên sẽ báo là không khả dụng.</td>
  </tr>
  <tr>
    <td width="332"><code>/new [session_name]</code></td>
    <td>Tạo phiên mới cho project hiện tại. Nếu bỏ qua tên, bot sẽ dùng mã định danh phiên thật. Nếu thiếu nhà cung cấp, project hoặc branch, bot sẽ hướng dẫn bước còn thiếu.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch</code></td>
    <td>Hiển thị các phiên mới nhất, mới nhất trước. Danh sách bao gồm cả phiên do bot quản lý và phiên CLI Codex/Copilot/Claude Code cục bộ của project hiện tại.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch page &lt;number&gt;</code></td>
    <td>Hiển thị trang khác của các phiên đã lưu.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch &lt;session_id&gt;</code></td>
    <td>Chuyển sang một phiên cụ thể bằng ID. Nếu bạn chọn phiên CLI cục bộ, bot sẽ import nó và tiếp tục từ đó.</td>
  </tr>
  <tr>
    <td width="332"><code>/compact</code></td>
    <td>Tạo một phiên rút gọn mới từ phiên đang hoạt động rồi chuyển sang phiên đó.</td>
  </tr>
  <tr>
    <td width="332"><code>/commit &lt;git commands&gt;</code></td>
    <td>Chạy các lệnh liên quan đến <code>git commit</code> đã được kiểm tra trong project của phiên hoạt động. Chỉ có khi <code>ENABLE_COMMIT_COMMAND=true</code>. Các lệnh Git có thay đổi yêu cầu project đã trusted.</td>
  </tr>
  <tr>
    <td width="332"><code>/diff</code></td>
    <td>Hiển thị tên các tệp đã thay đổi trong project của phiên đang hoạt động, tách riêng tệp đã theo dõi và tệp chưa theo dõi. Các tệp đã theo dõi có nút inline để mở diff của từng tệp.</td>
  </tr>
  <tr>
    <td width="332"><code>/pull</code></td>
    <td>Sau khi xác nhận, thực hiện Git pull từ <code>origin</code> cho branch của phiên đang hoạt động. Bot cũng làm mới branch mặc định khi cần.</td>
  </tr>
  <tr>
    <td width="332"><code>/push</code></td>
    <td>Thực hiện Git push đến <code>origin &lt;branch&gt;</code> cho phiên hoạt động hiện tại. Bot sẽ hỏi xác nhận trước khi push.</td>
  </tr>
  <tr>
    <td width="332"><code>/log</code></td>
    <td>Hiển thị năm commit Git mới nhất của project trong phiên đang hoạt động.</td>
  </tr>
  <tr>
    <td width="332"><code>/reset</code></td>
    <td>Chọn branch mặc định/hiện tại ở local hoặc <code>origin</code>, sau đó xác nhận <code>git reset --hard</code>. Mục tiêu remote sẽ được pull trước.</td>
  </tr>
  <tr>
    <td width="332"><code>/abort</code></td>
    <td>Hủy lần chạy tác nhân hiện tại của project hiện tại. Nếu còn các câu hỏi trong hàng đợi chờ xử lý, bot sẽ hỏi có tiếp tục hay không.</td>
  </tr>
</table>

<h2>⚙️ Biến môi trường</h2>

<h3>Đường dẫn tệp env chính:</h3>

<table>
  <tr>
    <td><code>CODING_AGENT_TELEGRAM_ENV_FILE</code></td>
    <td>Dùng khi bạn muốn app trỏ tới một tệp env cụ thể.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/.env_coding_agent_telegram</code></td>
    <td>Vị trí tệp env mặc định.</td>
  </tr>
  <tr>
    <td><code>./.env_coding_agent_telegram</code></td>
    <td>Chỉ dùng khi tệp local này đã tồn tại.</td>
  </tr>
</table>

<h3>Bắt buộc</h3>

<table>
  <tr>
    <td width="332"><code>WORKSPACE_ROOT</code></td>
    <td>Thư mục cha chứa các thư mục project của bạn.</td>
  </tr>
  <tr>
    <td width="332"><code>TELEGRAM_BOT_TOKENS</code></td>
    <td>Các Telegram bot token, ngăn cách bằng dấu phẩy.</td>
  </tr>
  <tr>
    <td width="332"><code>ALLOWED_CHAT_IDS</code></td>
    <td>Các Telegram private chat ID được phép dùng bot, ngăn cách bằng dấu phẩy.</td>
  </tr>
</table>

<h3>Cài đặt thường dùng</h3>

<table>
  <tr>
    <td width="332"><code>APP_LOCALE</code></td>
    <td>Ngôn ngữ UI cho các thông điệp bot dùng chung và mô tả lệnh. Giá trị hỗ trợ: <code>en</code>, <code>de</code>, <code>fr</code>, <code>ja</code>, <code>ko</code>, <code>nl</code>, <code>th</code>, <code>vi</code>, <code>zh-CN</code>, <code>zh-HK</code>, <code>zh-TW</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>DEFAULT_AGENT_PROVIDER</code></td>
    <td>Nhà cung cấp mặc định cho các phiên mới: <code>codex</code>, <code>copilot</code>, hoặc <code>claude</code>. Mặc định: <code>codex</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_BIN</code></td>
    <td>Lệnh dùng để chạy Codex CLI. Ứng dụng sẽ cố gắng tự động phát hiện đường dẫn của Codex được cài đặt trên máy khi khởi tạo <code>.env_coding_agent_telegram</code>. Ngoài ra, bạn có thể sử dụng <code>which codex</code> để xem đường dẫn.</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_BIN</code></td>
    <td>Lệnh dùng để chạy Copilot CLI. Ứng dụng sẽ cố gắng tự động phát hiện đường dẫn của Copilot được cài đặt trên máy khi khởi tạo <code>.env_coding_agent_telegram</code>. Ngoài ra, bạn có thể sử dụng <code>which copilot</code> để xem đường dẫn.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_BIN</code></td>
    <td>Lệnh dùng để chạy Claude Code CLI. Ứng dụng sẽ cố gắng tự động phát hiện đường dẫn của Claude được cài đặt trên máy khi khởi tạo <code>.env_coding_agent_telegram</code>. Ngoài ra, bạn có thể sử dụng <code>which claude</code> để xem đường dẫn.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL</code></td>
    <td>Ghi đè model Codex nếu cần. Để trống để dùng model mặc định của Codex CLI. Ví dụ: <code>gpt-5.4</code> <a href="https://developers.openai.com/codex/models" target="_blank">OpenAI Codex/OpenAI models</a></td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL</code></td>
    <td>Ghi đè model Copilot nếu cần. Để trống để dùng model mặc định của Copilot CLI. Ví dụ: <code>gpt-5.4</code>, <code>claude-sonnet-4.6</code> <a href="https://docs.github.com/en/copilot/reference/ai-models/supported-models" target="_blank">GitHub Copilot supported models</a></td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_MODEL</code></td>
    <td>Ghi đè model Claude Code nếu cần. Để trống để dùng model mặc định của Claude Code CLI. Ví dụ: <code>sonnet</code>, <code>opus</code>, <code>haiku</code> <a href="https://code.claude.com/docs/en/model-config" target="_blank">Claude Code model configuration</a></td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL_CHOICES</code></td>
    <td>Danh sách model, phân tách bằng dấu phẩy, được lệnh <code>/model</code> đưa ra cho Codex. Khi chưa đặt, giá trị trong <code>.env.example</code> đi kèm sẽ được dùng.</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL_CHOICES</code></td>
    <td>Danh sách model, phân tách bằng dấu phẩy, được lệnh <code>/model</code> đưa ra cho Copilot. Khi chưa đặt, giá trị trong <code>.env.example</code> đi kèm sẽ được dùng.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_MODEL_CHOICES</code></td>
    <td>Danh sách model, phân tách bằng dấu phẩy, được lệnh <code>/model</code> đưa ra cho Claude Code. Khi chưa đặt, giá trị trong <code>.env.example</code> đi kèm sẽ được dùng; nếu không có mẫu, dùng <code>sonnet,opus,fable,haiku</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_APPROVAL_POLICY</code></td>
    <td>Approval policy truyền cho Codex ở mỗi lần chạy (<code>-c approval_policy=…</code>). Nó ghi đè <code>~/.codex/config.toml</code>. Mặc định: <code>on-request</code>, cho phép Codex yêu cầu escalation vượt ra ngoài sandbox, yêu cầu này sau đó được quyết định bởi <code>approvals_reviewer</code> trong cấu hình Codex của bạn; app này không bao giờ chuyển tiếp các yêu cầu approval sang Telegram. Nếu không cấu hình reviewer nào, không có gì phê duyệt yêu cầu, nên các thao tác bị chặn vẫn thất bại. <code>never</code> nghĩa là Codex không bao giờ <i>xin</i> vượt ra ngoài sandbox, nên mọi thao tác bị sandbox chặn sẽ thất bại ngay lập tức. Cả hai giá trị đều <b>không</b> gỡ bỏ bất kỳ giới hạn nào của sandbox. Xem <i>"Vì sao Codex không thể tạo branch…"</i> trong FAQ.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SANDBOX_MODE</code></td>
    <td>Sandbox mode truyền cho Codex ở mỗi lần chạy (<code>-c sandbox_mode=…</code>). Nó ghi đè <code>~/.codex/config.toml</code>. Một trong các giá trị <code>read-only</code>, <code>workspace-write</code>, <code>danger-full-access</code>. Mặc định: <code>workspace-write</code>: chỉ cho phép ghi bên trong thư mục project và các thư mục tạm; <code>.git</code> vẫn ở chế độ chỉ đọc và truy cập mạng bị tắt. Việc tạo session mới luôn chạy ở <code>read-only</code>, bất kể giá trị này được đặt là gì.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SKIP_GIT_REPO_CHECK</code></td>
    <td>Nếu bật, luôn bỏ qua trusted-repo check của Codex.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_PERMISSION_MODE</code></td>
    <td>Chế độ phân quyền truyền cho Claude Code. Một trong các giá trị <code>default</code>, <code>acceptEdits</code>, <code>plan</code>, <code>auto</code>, <code>dontAsk</code>, <code>bypassPermissions</code>, <code>manual</code>. Mặc định: <code>bypassPermissions</code> (hoàn toàn tự động, vì không có terminal tương tác để xác nhận yêu cầu).</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_ALLOWED_TOOLS</code></td>
    <td>Danh sách allowlist các tool của Claude Code, ngăn cách bằng dấu phẩy, dùng cú pháp permission rule của Claude Code. Ví dụ: <code>Read,Edit,Bash(git *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_DISALLOWED_TOOLS</code></td>
    <td>Danh sách denylist các tool của Claude Code, ngăn cách bằng dấu phẩy. Ví dụ: <code>Bash(rm *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_COMMIT_COMMAND</code></td>
    <td>Bật lệnh Telegram <code>/commit</code>. Mặc định: <code>false</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>AGENT_HARD_TIMEOUT_SECONDS</code></td>
    <td>Timeout cứng cho một lần lần chạy tác nhân. Mặc định: <code>0</code> (tắt).</td>
  </tr>
  <tr>
    <td width="332"><code>LONG_GAP_WARNING_ENABLED</code></td>
    <td>Trước khi resume một session đã idle một thời gian <em>và</em> đã tích lũy đủ context khiến việc xử lý lại tốn kém, cảnh báo rằng prompt cache của provider có thể đã hết hạn — kèm các nút để compact trước hoặc cứ tiếp tục. Mặc định: <code>true</code>. Xem FAQ bên dưới.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_LONG_GAP_SECONDS</code></td>
    <td>Ngưỡng idle tính bằng giây trước khi cảnh báo kích hoạt cho session Claude Code. Mặc định: <code>3600</code> (1 giờ, khớp với cửa sổ prompt-cache mở rộng của Claude Code).</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_LONG_GAP_SECONDS</code></td>
    <td>Ngưỡng idle tính bằng giây trước khi cảnh báo kích hoạt cho session Codex. Mặc định: <code>3600</code> (1 giờ, giống Claude; OpenAI không tài liệu hóa số liệu hết hạn cache dựa trên idle cho Codex, và cache riêng của Codex nhìn chung cũng ngắn hạn hơn Claude, nên khớp với ngưỡng của Claude không làm giảm độ chính xác -- kết hợp với size gate để các session nhỏ không gây phiền).</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_LONG_GAP_SECONDS</code></td>
    <td>Ngưỡng idle tính bằng giây trước khi cảnh báo kích hoạt cho session Copilot. Mặc định: <code>0</code> (tắt). Tài liệu chính thức của GitHub nêu rõ Copilot CLI không có inactivity timeout và đã tự động nén (auto-compact) context của chính nó (quanh mức sử dụng 80-95%) -- không có rủi ro nào liên quan đến idle cần cảnh báo ở đây, nên phần này để cơ chế riêng của Copilot xử lý thay vì tự bịa ra một cái. Đặt giá trị dương nếu bạn vẫn muốn có nhắc nhở dựa trên idle cho Copilot.</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_TEXT_FILE_MAX_BYTES</code></td>
    <td>Kích thước tệp tối đa mà bot sẽ đọc dưới dạng văn bản khi tạo ảnh chụp nhanh trước/sau cho diff của từng run. Mặc định: <code>200000</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>MAX_TELEGRAM_MESSAGE_LENGTH</code></td>
    <td>Kích thước tin nhắn tối đa trước khi app tách phản hồi. Mặc định: <code>3000</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SENSITIVE_DIFF_FILTER</code></td>
    <td>Ẩn diff của các tệp nhạy cảm. Mặc định: <code>true</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SECRET_SCRUB_FILTER</code></td>
    <td>Che tokens, keys, giá trị <code>.env</code>, certificates và các đầu ra giống bí mật trước khi gửi về Telegram. Mặc định: <code>true</code> (rất nên bật).</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_INCLUDE_PATH_GLOBS</code></td>
    <td>Luôn đưa các path khớp điều kiện vào diff. Ví dụ: <code>.github/*,.profile.test,.profile.prod</code></td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_EXCLUDE_PATH_GLOBS</code></td>
    <td>Thêm các rule loại trừ diff ngoài bộ mặc định của package. Ví dụ: <code>.*,personal/*,sensitive*.txt</code> Lưu ý: <code>.*</code> khớp cả path ẩn, gồm cả tệp trong thư mục ẩn.</td>
  </tr>
</table>


<h3>Chuyển giọng nói thành văn bản</h3>

<table>
  <tr>
    <td width="332"><code>ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT</code></td>
    <td>Mặc định: <code>false</code>. Nếu bật <code>true</code>, hệ thống sẽ nhận dạng tin nhắn thoại và tệp âm thanh. Hệ thống sẽ kiểm tra các binary hoặc thư viện cần thiết và nhắc người dùng cài đặt nếu còn thiếu.</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_MODEL</code></td>
    <td>Mô hình dùng cho Whisper STT. Mặc định: <code>base</code><br />Các mô hình khả dụng: <code>tiny</code> khoảng <code>72 MB</code>, <code>base</code> khoảng <code>139 MB</code>, <code>large-v3-turbo</code> khoảng <code>1.5 GB</code><br />Mô hình sẽ được tự động tải xuống khi bạn gửi tin nhắn thoại đầu tiên. Khuyến nghị: <code>base</code> cho nhu cầu chung. Nếu muốn độ chính xác và chất lượng tốt hơn, bạn có thể thử <code>turbo</code>.</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_TIMEOUT_SECONDS</code></td>
    <td>Mặc định: <code>120</code>. Thời gian chờ cho tiến trình STT. Thông thường STT đủ nhanh, nhưng nếu bạn chọn <code>turbo</code>, lần gửi tin nhắn thoại đầu tiên có thể vượt quá thời gian chờ do phải tải mô hình, tùy theo tốc độ mạng.</td>
  </tr>
</table>

<h3>Trạng thái và log</h3>

<table>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json</code></td>
    <td>Tệp trạng thái phiên chính.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json.bak</code></td>
    <td>Tệp sao lưu trạng thái.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/logs</code></td>
    <td>Thư mục log.</td>
  </tr>
</table>

Ví dụ:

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

## 🧠 Quản lý phiên

Phiên được tách theo:

- Telegram bot
- Telegram chat

Vì vậy cùng một tài khoản Telegram có thể dùng nhiều bot mà không làm lẫn phiên.

Ví dụ:

- Bot A + chat của bạn -> việc backend
- Bot B + chat của bạn -> việc frontend
- Bot C + chat của bạn -> việc infra

phiên hoạt động cũng gắn với:

- thư mục dự án
- nhà cung cấp
- branch name nếu có

<details>
<summary><b>Mỗi phiên lưu:</b></summary>

- tên phiên
- thư mục dự án
- branch name
- nhà cung cấp
- timestamps
- phiên hoạt động được chọn cho phạm vi bot/chat đó
</details>

### 🔓 Khóa đồng thời workspace

Chỉ có thể có một lần chạy tác nhân hoạt động trên mỗi **thư mục dự án** tại một thời điểm, bất kể chat hay Telegram bot nào khởi chạy.

- **dự án đang bận**: workspace đó đã có một lần chạy tác nhân đang chạy
- **tác nhân đang bận**: chính run đó vẫn đang xử lý yêu cầu hiện tại

Bot cố ý áp dụng giới hạn này để hai agent không ghi vào cùng một workspace cùng lúc. Điều đó giúp tránh sửa đổi xung đột và giảm nguy cơ hỏng dữ liệu.

Nếu có tin nhắn đến khi cùng project đã có agent chạy, bot sẽ trả lời ngay:

> ⏳ Đã có agent đang chạy trên project này. Hãy đợi cho đến khi nó hoàn tất.

Lock được giữ trong bộ nhớ, không phải trên đĩa, nên sẽ tự giải phóng khi agent hoàn tất, lỗi hoặc khi server khởi động lại.

### Câu hỏi của Claude

Claude sử dụng yêu cầu `AskUserQuestion` có cấu trúc để hiển thị các lựa chọn trong Telegram, hỗ trợ nhiều câu hỏi và chọn nhiều đáp án. Chọn câu trả lời rồi nhấn **Gửi câu trả lời**, hoặc nhập câu trả lời hay câu hỏi mới. Văn bản bạn nhập được chuyển ngay đến yêu cầu Claude đang chờ, thay vì xếp vào hàng đợi phía sau yêu cầu đó. Hủy sẽ đóng các câu hỏi; `/abort` sẽ dừng lượt chạy. Các nút hết hiệu lực khi yêu cầu kết thúc hoặc bot khởi động lại.

Văn bản thông thường và danh sách đánh số của Claude không tạo nút. Codex và Copilot vẫn giữ các nút trả lời nhanh dựa trên văn bản như trước; các nút này là tùy chọn và không chặn câu hỏi tiếp theo được nhập trực tiếp.

Tính năng này sử dụng giao thức điều khiển `stream-json` hai chiều của Claude CLI, cũng được Agent SDK sử dụng, mà không thêm phụ thuộc SDK hay thay đổi yêu cầu về phiên bản Python. Quá trình bắt tay kết nối đã được kiểm tra với Claude Code 2.1.284. Hãy cập nhật Claude Code. Cấu hình `dontAsk` hoặc cấm `AskUserQuestion` sẽ vô hiệu hóa câu hỏi có cấu trúc; bot không ghi đè các thiết lập quyền này.

### 💬 Câu hỏi trong hàng đợi

Nếu project hiện tại đã có lần chạy tác nhân đang chạy, các tin nhắn văn bản gửi sau sẽ không bị từ chối mà được đưa vào queue.

- câu hỏi mới được nối vào tệp queued-questions trên đĩa
- agent hiện tại tiếp tục làm yêu cầu trước đó
- khi run đó kết thúc bình thường, bot tự động bắt đầu xử lý các câu hỏi trong hàng đợi

Nếu run hiện tại bị abort và vẫn còn các câu hỏi trong hàng đợi, bot sẽ không tự tiếp tục. Bot sẽ hỏi có muốn tiếp tục xử lý phần còn lại theo dạng gộp hay từng câu một hay không.

## ⚠️ Diff (thay đổi tệp)

_Trong mỗi lần chạy tác nhân, bot cũng tạo một ảnh chụp nhanh trước/sau nhẹ của project để có thể tóm tắt các tệp thay đổi và gửi diff về Telegram. Bản chụp nhanh này do chính bot app tạo ra, không phải bởi Codex, Copilot, hay Claude Code._

**Ghi chú về ảnh chụp nhanh:**

- app quét thư mục dự án trước và sau mỗi run
- với tệp văn bản thông thường, app ưu tiên diff ảnh chụp nhanh theo từng run hơn là diff so với git head
- các thư mục phụ thuộc, bộ đệm và runtime phổ biến cũng bị bỏ qua
- tệp nhị phân và tệp lớn hơn `SNAPSHOT_TEXT_FILE_MAX_BYTES` sẽ không được đọc như văn bản
- với project rất lớn, lần quét bổ sung này có thể làm tăng đáng kể I/O và bộ nhớ
- nếu ảnh chụp nhanh không thể biểu diễn tệp dưới dạng văn bản, app sẽ fallback sang `git diff` khi có thể
- với tệp lớn hoặc không phải văn bản, diff vẫn có thể bị bỏ qua và thay bằng thông báo ngắn

Các rule loại trừ ảnh chụp nhanh nằm trong tài nguyên gói:

- `src/coding_agent_telegram/resources/ảnh chụp nhanh_excluded_dir_names.txt`
- `src/coding_agent_telegram/resources/ảnh chụp nhanh_excluded_dir_globs.txt`
- `src/coding_agent_telegram/resources/ảnh chụp nhanh_excluded_file_globs.txt`

Bạn có thể override các giá trị mặc định này trong file env mà không cần sửa package đã cài:

- `SNAPSHOT_INCLUDE_PATH_GLOBS`
  Luôn đưa các path khớp vào diff.
  Ví dụ: `.github/*,.profile.test,.profile.prod`

- `SNAPSHOT_EXCLUDE_PATH_GLOBS`
  Thêm các diff exclusion ngoài bộ mặc định của package.
  Ví dụ: `.*,personal/*,sensitive*.txt`
  Lưu ý: `.*` khớp cả đường dẫn ẩn, kể cả tệp trong thư mục ẩn.

Nếu include và exclude cùng khớp, include sẽ được ưu tiên.

## 🌿 Hành vi của Branch

Bot coi project và branch là một cặp đi cùng nhau.

- việc chọn project sẽ không âm thầm chọn một branch không liên quan
- nếu cần branch, bot sẽ yêu cầu bạn chọn
- khi thông tin branch được hiển thị trong các thông báo liên quan đến phiên, project và branch sẽ được hiển thị cùng nhau

Khi bạn tạo hoặc đổi branch, bot sẽ hướng dẫn rõ source:

- <code>local/&lt;branch&gt;</code> nghĩa là dùng local branch làm source
- <code>origin/&lt;branch&gt;</code> nghĩa là cập nhật từ remote branch trước rồi mới chuyển

Nếu bot phát hiện branch lưu trong phiên không khớp với branch hiện tại của repository, bot sẽ không tiếp tục một cách mù quáng. Bot sẽ hỏi bạn muốn dùng branch nào:

- giữ branch đã lưu trong phiên
- giữ branch hiện tại của repository

Nếu source branch bạn muốn không còn, bot sẽ đưa ra các fallback source dựa trên default branch và current branch thay vì để bạn đối mặt với Git error thô.

## 🔐 Hành vi trust của Git

- thư mục đã tồn tại sẽ tuân theo `CODEX_SKIP_GIT_REPO_CHECK`
- thư mục được tạo qua `/project <name>` sẽ được app này đánh dấu là trusted
- thư mục đã có sẵn được chọn qua `/project <name>` sẽ vẫn là untrusted cho đến khi bạn xác nhận trust trong Telegram
- vì vậy các thư mục dự án mới tạo có thể dùng ngay
- có thể tắt hoàn toàn `/commit` bằng `ENABLE_COMMIT_COMMAND`
- các thao tác `/commit` có sửa đổi chỉ được phép trên trusted project

## 🪵 Nhật ký

Log được ghi **cả ra stdout và vào file log quay vòng** dưới:

- `~/.coding-agent-telegram/logs` (quay vòng ở 10 MB, giữ 3 bản sao)

> **Lưu ý:** nếu bạn vừa xem terminal vừa tail file log, mỗi thông điệp sẽ xuất hiện hai lần. Đây là hành vi bình thường. Hãy chỉ xem một nơi tại một thời điểm.

<details>
<summary><b>Các sự kiện thường được ghi log</b></summary>

- bot khởi động và bắt đầu polling
- chọn project
- tạo phiên
- chuyển phiên
- báo cáo phiên hoạt động
- chạy bình thường (bao gồm audit log line với prompt đã được rút gọn)
- thay phiên sau khi resume thất bại
- warnings và runtime errors
</details>

## 🗂️ Cấu trúc dự án

- `src/coding_agent_telegram/`
  mã nguồn chính của ứng dụng

- `tests/`
  bộ kiểm thử

- `startup.sh`
  entrypoint bootstrap và startup cục bộ

- `src/coding_agent_telegram/resources/.env.example`
  mẫu environment chính được dùng cả khi chạy từ repo và khi cài dưới dạng package

- `pyproject.toml`
  cấu hình đóng gói và dependencies

## 📦 Quy ước phiên bản release

Phiên bản package được suy ra từ Git tags.

- TestPyPI/testing: `v2026.3.26.dev1`
- PyPI prerelease: `v2026.3.26rc1`
- PyPI stable: `v2026.3.26`

## ❓ FAQ / Khắc phục sự cố

<details>
<summary><b>Vì sao Codex không thể tạo branch, commit, hay chạy Gradle/SwiftPM từ Telegram, trong khi <code>codex</code> trong terminal của tôi lại làm được?</b></summary>

Vì app này chạy Codex với một policy cố định, trên thực tế chặt chẽ hơn terminal của bạn, dù bản thân sandbox là như nhau.

Ở mỗi lần chạy Codex, app này truyền `-c approval_policy=$CODEX_APPROVAL_POLICY -c sandbox_mode=$CODEX_SANDBOX_MODE`, thứ này **ghi đè** mọi giá trị trong `~/.codex/config.toml`. Giá trị mặc định là `on-request` và `workspace-write`.

**`workspace-write` cho phép những gì**

| | Được phép? |
|---|---|
| Đọc bất kỳ tệp nào | Có |
| Ghi bên trong thư mục project, `/tmp`, `$TMPDIR` | Có |
| Ghi vào `.git` trong project (tạo branch, commit, `git worktree add`) | **Không**, `.git` ở chế độ chỉ đọc |
| Ghi vào `.codex`, `.agents` trong project | Không |
| Ghi vào bất kỳ đâu dưới thư mục home của bạn (ví dụ `~/.gradle`, `~/Library/Caches`, `~/.cache`, `~/.pyenv/shims`) | Không |
| Truy cập mạng, kể cả local socket | Không |

**`never` nghĩa là gì**

`never` **không** có nghĩa là "không bao giờ bị chặn". Nó có nghĩa là Codex không bao giờ được phép *xin* nhiều hơn những gì sandbox cho phép. Vì vậy mọi thao tác bị chặn đều thất bại ngay lập tức. Các dấu hiệu thường gặp trong một session Codex:

- Codex nói rằng nó chỉ có quyền đọc với `.git` và không thể tạo branch hay commit
- Gradle: `Could not create service of type FileLockContentionHandler … java.net.SocketException: Operation not permitted`
- SwiftPM: `… is not accessible or not writable, disabling user-level cache features`, sau đó là `unable to open output file '~/.cache/clang/ModuleCache/…'`
- `pyenv: cannot rehash: ~/.pyenv/shims isn't writable`

**Vì sao terminal của bạn không gặp vấn đề này**

Một session `codex` tương tác thường chạy với cùng sandbox `workspace-write`, nhưng với `approval_policy=on-request`. Khi một lệnh cần nhiều hơn (ghi vào `.git`, tải xuống, cache nằm ngoài project), Codex chạy lại lệnh đó kèm một yêu cầu escalation. Nếu `~/.codex/config.toml` của bạn đặt một reviewer tự động, ví dụ `approvals_reviewer = "guardian_subagent"`, reviewer đó sẽ chấp thuận hoặc từ chối yêu cầu và bạn không bao giờ thấy prompt nào. Vậy nên terminal *thực sự* vượt ra ngoài sandbox; chỉ là nó làm việc đó một cách lặng lẽ. Với `never`, con đường đó không tồn tại. Với `on-request` mặc định, con đường đó tồn tại, nhưng chỉ khi đã cấu hình reviewer.

**Chọn cấu hình**

| `CODEX_APPROVAL_POLICY` + `CODEX_SANDBOX_MODE` | Prompt trong Telegram | Có thể vượt ra ngoài sandbox? |
|---|---|---|
| `never` + `workspace-write` | Không có | Không. Các thao tác bị chặn sẽ thất bại. |
| `on-request` + `workspace-write` (mặc định) | Không có (app này không chuyển tiếp prompt) | Chỉ khi cấu hình Codex của bạn có một `approvals_reviewer` chấp thuận yêu cầu. Nếu không có, không ai có thể chấp thuận, nên hãy coi như không được chấp thuận. |
| `never` + `danger-full-access` | Không có | Không có sandbox nào. Codex có thể làm mọi thứ mà tài khoản người dùng của bạn làm được. |

`on-request` (mặc định) cho Codex phạm vi *rộng hơn* `never`, chứ không hẹp hơn: cùng sandbox, cộng thêm một lối thoát khỏi nó khi reviewer đồng ý. Chọn `never` nếu bạn muốn các thao tác bị chặn thất bại ngay lập tức mà không bao giờ yêu cầu escalation. Giữ `on-request` nếu bạn muốn bot hoạt động giống terminal của mình và bạn vốn đã dựa vào một reviewer tự động ở đó. Chỉ chọn `danger-full-access` cho những project và prompt mà bạn hoàn toàn tin tưởng.

**Kiểm tra điều gì đã xảy ra trong một session**

Log session của Codex nằm tại `~/.codex/sessions/YYYY/MM/DD/rollout-*-<session-id>.jsonl`. Tìm trong tệp `Operation not permitted` hoặc `not writable` để thấy các lần sandbox từ chối, và `require_escalated` để thấy các yêu cầu escalation. Các mục `turn_context` cho thấy `approval_policy` và sandbox mà một lượt thực sự đã chạy.
</details>

<details>
<summary><b>Vì sao <code>claude --resume</code> trong terminal thường không hiển thị các session tạo từ Telegram?</b></summary>

Đây là hành vi bình thường của Claude Code CLI, không phải lỗi của app này.

Các session do bot này tạo chạy qua chế độ headless `-p`/print của Claude Code. Claude Code gắn nhãn mọi session khởi động theo cách đó trong transcript là `entrypoint: "sdk-cli"`, khác với `entrypoint: "cli"` của một session bạn khởi động bằng cách gõ trực tiếp `claude` trong terminal. Bộ chọn `claude --resume` tương tác (không kèm session ID) chỉ liệt kê các session có entrypoint `cli` — nó cố tình ẩn các lần chạy headless/do SDK điều khiển, coi đó là output tự động hóa chứ không phải cuộc hội thoại được thiết kế để resume bằng tay.

Bản thân dữ liệu session không hề mất hay khác đi — đó vẫn là một session Claude Code bình thường, resume được đầy đủ, lưu tại `~/.claude/projects/<encoded-project-path>/<session-id>.jsonl`. Khi đã có ID, bạn có thể resume trực tiếp:

```bash
claude --resume <session-id>
```

Đây chính là lý do app này có cơ chế dò session riêng (được `/switch` sử dụng) thay vì dựa vào bộ chọn native — nó quét trực tiếp các tệp JSONL và khớp theo project path, nên các session tạo từ Telegram vẫn xuất hiện ở đó dù không bao giờ xuất hiện trong `claude --resume` thông thường.

Codex và Copilot không tạo ra sự phân biệt tương tác-so-với-headless này trong các lệnh resume/list riêng của chúng, đó là lý do session của các provider này vẫn hiển thị bình thường trong terminal thông thường.
</details>

<details>
<summary><b>App này có tốn nhiều token hơn việc dùng trực tiếp terminal Claude Code không?</b></summary>

Không phải do chênh lệch overhead cố hữu trên mỗi lần gọi — headless (`-p`) và Claude Code tương tác dùng cùng giao thức nền và cùng biểu giá. Nhưng trong thực tế, việc dùng Telegram 24/7 có thể tốn token nhiều hơn rõ rệt so với dùng terminal thông thường, vì hai lý do cộng dồn:

- **Session có thể phình to không giới hạn.** Vì bot tiện lợi tiếp tục resume cùng một session qua nhiều giờ hoặc nhiều ngày, một session có thể tích lũy hàng trăm lượt và transcript nặng vài megabyte nếu bạn không bao giờ luân chuyển nó. Trong terminal tương tác, bạn thường sẽ hoàn thành một việc rồi bắt đầu mới ở lần sau, giữ context nhỏ hơn một cách tự nhiên.
- **Khoảng idle giữa các tin nhắn Telegram làm hết hạn prompt cache.** Prompt cache của Claude có TTL ngắn. Nếu bạn trả lời trong khoảng đó, các lượt tiếp theo là cache read rẻ. Nếu có khoảng nghỉ dài (ví dụ bạn ngủ rồi trả lời vào sáng hôm sau), *toàn bộ* context đã tích lũy phải được xử lý lại từ đầu ở tin nhắn tiếp theo dưới dạng một lần cache write đắt hơn nhiều — và chi phí này tăng theo kích thước session đã đạt được tại thời điểm đó. Đó là lý do usage có thể tăng vọt ngay khi bạn gửi tin nhắn đầu tiên trong ngày, kể cả trước giờ "cao điểm".

**Cách giảm thiểu:** định kỳ chạy `/compact` trên các session tồn tại lâu (app này hỗ trợ như một lệnh Telegram) thay vì để một session chạy vô thời hạn, đặc biệt nếu bạn nhận thấy nó đã idle một thời gian dài. Bắt đầu một session `/new` mới cho công việc không liên quan cũng giúp giữ context — và chi phí — trong tầm kiểm soát.

Giờ đây app cũng tự động làm việc này, bằng cách kết hợp hai tín hiệu theo từng provider để chỉ làm gián đoạn bạn khi thực sự đáng: một ngưỡng idle (`CLAUDE_LONG_GAP_SECONDS` / `CODEX_LONG_GAP_SECONDS` / `COPILOT_LONG_GAP_SECONDS`) *và* lượng context mà session đã tích lũy (bỏ qua cảnh báo cho các session nhỏ/rẻ ngay cả khi đã idle một lúc, vì xử lý lại từ đầu khi đó gần như không đáng kể). Mặc định: 1 giờ cho cả Claude Code lẫn Codex -- con số của Claude có bằng chứng thực tế hỗ trợ (xem ở trên), và dù OpenAI không tài liệu hóa cho Codex, cache riêng của Codex nhìn chung cũng ngắn hạn hơn Claude, nên khớp với ngưỡng của Claude không tốn gì về độ chính xác mà chỉ giúp giảm số lần gián đoạn, nhất là khi giờ đã kết hợp với size gate; và tắt theo mặc định cho Copilot, vì [tài liệu chính thức của GitHub](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management) nêu rõ Copilot CLI hoàn toàn không có inactivity timeout và đã tự động nén context của chính nó (quanh mức sử dụng 80-95%) -- không có gì liên quan đến idle cần cảnh báo ở đó, nên phần này để cơ chế riêng của Copilot xử lý thay vì tự bịa ra một cái. Đặt `COPILOT_LONG_GAP_SECONDS` thành giá trị dương nếu bạn vẫn muốn có nhắc nhở dựa trên idle cho Copilot.

Khi cả ngưỡng idle và size gate đều thỏa mãn, app sẽ giữ tin nhắn của bạn lại và hỏi:

> ⏳ Session này đã idle {gap}. Resume ngay bây giờ nhiều khả năng sẽ xử lý lại toàn bộ cuộc hội thoại từ đầu (cache phản hồi của provider có lẽ đã hết hạn), có thể tốn token nhiều hơn đáng kể so với bình thường. Compact cũng phải xử lý lại context hiện tại một lần để viết bản tóm tắt, nên cũng có thể tốn nhiều token nếu session này đã lớn. Chuyển sang session mới sẽ bỏ qua hoàn toàn việc xử lý lại đó, nhưng sẽ bắt đầu mà không có bất kỳ ký ức nào về cuộc hội thoại này. Chuyển sang session mới, compact trước, hay cứ tiếp tục?
>
> [🆕 Chuyển sang session mới]
> [🔄 Compact trước]
> [⚠️ Cứ tiếp tục]

Lưu ý rằng bản thân `/compact` cũng không miễn phí chi phí này: nó hoạt động bằng cách resume session hiện tại (có thể đã nguội) và yêu cầu nó tự tóm tắt, nên vẫn phải trả chi phí xử lý lại toàn bộ transcript một lần giống như khi trả lời bình thường — điểm khác là bạn chỉ phải trả chi phí đó một lần thay vì ở mỗi lượt tiếp theo, vì session kết quả bắt đầu nhỏ. **Chuyển sang session mới** là lựa chọn duy nhất tránh hoàn toàn việc xử lý lại đó: nó từ bỏ context của session cũ mà không bao giờ resume nó, rồi bắt đầu hoàn toàn mới — đánh đổi bằng việc mất hoàn toàn context đó thay vì nén nó thành bản tóm tắt.

Chọn **Chuyển sang session mới** sẽ khởi tạo một session mới hoàn toàn trống, rồi tiếp tục với tin nhắn của bạn ở đó — được đặt tên theo session cũ với hậu tố `-newN` tăng dần (ví dụ `fix-bug` → `fix-bug-new1` → `fix-bug-new2` nếu chuyển lần nữa), để bạn vẫn phân biệt được với bản gốc trong `/switch`. Chọn **Compact trước** sẽ tóm tắt session, khởi tạo một session mới từ bản tóm tắt đó, rồi tiếp tục với tin nhắn của bạn trên session mới — được đặt tên tương tự nhưng dùng hậu tố `-resumeN` (ví dụ `fix-bug` → `fix-bug-resume1` → `fix-bug-resume2` ở lần compact tiếp theo). Chọn **Cứ tiếp tục** thì chỉ đơn giản là tiếp tục trên session hiện có như bình thường. Có thể tắt toàn bộ cơ chế kiểm tra này bằng `LONG_GAP_WARNING_ENABLED=false`.
</details>

<details>
<summary><b>Các phiên Claude đột nhiên thất bại với "Failed to authenticate: OAuth session expired and could not be refreshed"</b></summary>

Điều này có thể xảy ra ngay cả khi `claude auth status` báo bạn đã đăng nhập, và ngay cả ngay sau khi bạn vừa đăng nhập lại. Phiên OAuth tương tác mà Claude Code thường dùng có thể ngừng hoạt động riêng đối với cách bot này tạo phiên theo kiểu headless, subprocess tách biệt, mà không phải do lỗi đăng nhập thực sự của bạn — điều này đã được ghi nhận sau khi Claude Code CLI tự động cập nhật, và cũng có thể xảy ra không liên tục.

Nếu người dùng gặp phải trực tiếp qua `/new`, một phiên được resume, hoặc bất kỳ tin nhắn nào, bot sẽ nhận ra lỗi cụ thể này và trả lời ngay với hướng dẫn khắc phục, thay vì lỗi CLI thô.

**Để khắc phục**, trên máy chủ đang chạy bot:

1. Chạy `claude setup-token` và chấp thuận quyền truy cập trong trình duyệt vừa mở. **Token thật sau đó được in ra trong terminal của bạn (bắt đầu bằng `sk-ant-oat01-`), không hiển thị ở đâu trong trình duyệt** — sao chép thứ gì đó từ chính trang trình duyệt thay vì terminal là lỗi thường gặp và sẽ không hoạt động. Việc này tạo ra một token xác thực tồn tại lâu dài (khoảng 1 năm), là cơ chế được Anthropic chính thức hỗ trợ cho việc sử dụng headless/tự động hóa (giống cơ chế dùng cho GitHub Actions) — khác với phiên OAuth tương tác, nó không phụ thuộc vào việc Keychain/làm mới phiên hoạt động từ một tiến trình nền tách biệt, nên sau khi thiết lập, dự kiến sẽ không cần đụng vào lại cho đến khi nó hết hạn.
2. Sao chép token được in ra, sau đó lưu nó bằng lệnh phù hợp với cách bạn chạy ứng dụng này — phản hồi của chính bot sẽ tự động chọn lệnh đúng, nhưng để tham khảo:
   - Cài qua `pip` hoặc `install.sh` một dòng (Quick Start Cách A/B): `coding-agent-telegram claude-auth <token>`
   - Chạy từ repository đã clone bằng `./startup.sh` (Quick Start Cách C): `./startup.sh claude-auth <token>`

   Cả hai lệnh đều lưu token dưới dạng `CLAUDE_CODE_OAUTH_TOKEN` trong file env của bạn và kiểm tra lại ngay xác thực Claude, nên bạn biết ngay kết quả đạt/không đạt thay vì khởi động lại mù quáng rồi hy vọng.
3. Khởi động lại bot để tiến trình đang chạy nhận thay đổi này.

Bạn cũng có thể bỏ qua lệnh và tự đặt `CLAUDE_CODE_OAUTH_TOKEN=<token>` trực tiếp trong file env (`.env_coding_agent_telegram`) — hai lệnh ở trên chỉ là lớp bọc tiện lợi để làm đúng việc đó, cộng thêm bước xác minh.
</details>

## 📌 Ghi chú

- Dự án này dành cho người dùng chạy agent cục bộ trên chính máy của mình.
- Telegram bot là lớp điều khiển, không phải môi trường thực thi.
- Nếu bạn chạy nhiều bot, tất cả vẫn có thể được quản lý bởi một server process duy nhất.
