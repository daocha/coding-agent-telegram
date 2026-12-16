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
  <p><strong>เบา รองรับหลายบอต หลายเซสชัน หลายงาน พร้อม AI Coding Agent ทำงานได้ 24/7</strong></p>
  <p>ควบคุม AI Coding Agent ที่รันในเครื่องของคุณจากที่ไหนก็ได้ผ่าน Telegram</p>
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

   ## ✨ ทำไมถึงควรใช้
  - ✅ เบา: ไม่ต้องใช้เฟรมเวิร์กหนัก ๆ และตรวจสอบการทำงานได้ง่าย
  - ✅ หลายบอต: รองรับหลายแชต หลายเซสชัน
  - ✅ ใช้ Telegram เพื่อควบคุม Codex / Copilot / Claude Code CLI
  - ✅ ตรวจคำตอบและไฟล์ที่ถูกแก้ได้ง่ายใน code block
  - ✅ ส่งคำถามต่อคิวไว้ได้ระหว่างที่ agent กำลังทำงาน
  - ✅ รองรับ ✏️ ข้อความ, 🌄 รูปภาพ และ 🎙️ ข้อความเสียง

   ## 🔁 สลับอุปกรณ์และเซสชันได้ลื่นไหล

  เริ่มเซสชันจาก Telegram แล้วค่อยกลับไปทำต่อบนคอมพิวเตอร์ด้วยเซสชัน Codex/Copilot/Claude Code CLI เดิมได้ทันที และใช้ `/switch` เพื่อสลับกลับไปมาระหว่าง Telegram กับ command line ได้อย่างง่ายดาย
  
  - ใช้ `/switch` เพื่อทำงานต่อจากเซสชันในเครื่อง
  - รองรับเซสชันย้อนหลัง

   ## 🛠️ ตัวอย่าง flow การใช้งานบนเครื่อง
   ```bash
   coding-agent-telegram # หรือรัน ./startup.sh
   ```

   ##### ใน Telegram:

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

→ ติดตั้งด้วยคำสั่งบรรทัดเดียว: 
```
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

<table>
   <tr>
   <td width="65%" valign="top">

   ## 🔐 ความปลอดภัย

- กำหนด whitelist สำหรับแชตส่วนตัวด้วย `ALLOWED_CHAT_IDS`
- อนุญาตให้มี agent ที่ทำงานอยู่ได้เพียงหนึ่งตัวต่อหนึ่ง project เพื่อลดการเขียนทับกัน
- ซ่อน diff ของไฟล์ที่มีข้อมูลอ่อนไหว
- ปิดบัง API keys, tokens, ค่าใน `.env`, certificates, SSH keys และข้อมูลลักษณะใกล้เคียงกับความลับก่อนส่งกลับไปที่ Telegram
- ข้อมูล runtime ของแอปเก็บไว้ใต้ `~/.coding-agent-telegram`
- โฟลเดอร์ที่มีอยู่เดิมอาจต้องยืนยัน trust ก่อนทำ Git operation ที่มีการแก้ไข
- เซิร์ฟเวอร์ไม่มีการเรียกใช้งานภายนอกแบบซ่อน ทุกอย่างยังอยู่ในการควบคุมของคุณ
- โดยค่าเริ่มต้นจะรัน Codex ภายใน sandbox (`workspace-write`) จึงไม่ต้องให้สิทธิ์ `danger-full-access` sandbox จะบล็อกการเขียนลง `.git`, การเข้าถึง network และการเขียนนอก project ดู FAQ ว่าหมายความว่าอย่างไรและเปลี่ยนได้อย่างไร
- การเชื่อมต่อกับ Claude Code รองรับการกำหนด permission mode และรายการ allow/deny ของ tools ได้
   </td>
   <td width="35%" valign="top">

   ## ✅ สิ่งที่ต้องมี

ก่อนเริ่มเซิร์ฟเวอร์ โปรดเตรียม:

- Python 3.9 ขึ้นไป
- Telegram bot token จาก _@BotFather_
- Telegram chat ID ของคุณ
- ติดตั้ง Codex CLI และ/หรือ Copilot CLI และ/หรือ Claude Code CLI ไว้ในเครื่องแล้ว
- [ติดตั้ง Codex CLI](https://developers.openai.com/codex/cli) / [ติดตั้ง Copilot CLI](https://github.com/features/copilot/cli) / [ติดตั้ง Claude Code CLI](https://code.claude.com/docs/en/quickstart)
- [ทางเลือก] Whisper, ffmpeg
   </td>
   </tr>
</table>

## 🦞 ถ้ามี Openclaw อยู่แล้ว ทำไมยังต้องใช้ตัวนี้?
Openclaw มีความสามารถครบมาก และมี agent loop แบบรวมมาให้แล้วชื่อ Pi-Agent เหมาะกับ use case ที่หลากหลายกว่า ผมเองก็ชอบ Openclaw และเคยใช้มันเขียนโค้ดเหมือนกัน แต่สำหรับ coding โดยตรง มันไม่ใช่ตัวเลือกที่ดีที่สุดเสมอไป เพราะมี system prompt ขนาดใหญ่และ context ที่ติดมาด้วยมากกว่า Claude Code / Codex / Copilot จึงมักทำงานด้าน coding ได้มีประสิทธิภาพกว่า แม่นยำกว่า ตรงประเด็นกว่า และเสียสมาธิน้อยกว่า โปรเจ็กต์นี้ตั้งใจให้เรียบง่ายมาก โดยเชื่อมต่อกับ Codex / Copilot / Claude Code CLI เท่านั้น ดังนั้นคุณจึงมอบหมายงานให้ Codex / Copilot / Claude Code ทำได้โดยตรง

## 🆚 ทำไมฉันจึงต้องใช้ coding-agent-telegram หากมี Claude Code + Telegram Plugin อยู่แล้ว?

| ความสามารถ | Claude Code + Telegram Plugin อย่างเป็นทางการ | coding-agent-telegram (รองรับ Claude) |
|------------|-------------------------------------------------|----------------------------------------|
| แชทกับ AI ผ่าน Telegram | ✅ | ✅ |
| แก้ไขโค้ดในเครื่องและรันคำสั่ง | ✅ | ✅ |
| ต้องมี CLI session ที่กำลังทำงานอยู่ก่อน | **ใช่** | **ไม่ใช่** (เริ่มต้นหรือกลับมาใช้ session เดิมโดยอัตโนมัติ) |
| รองรับผู้ให้บริการ AI หลายราย | ❌ รองรับเฉพาะ Claude | ✅ Claude Code, Codex CLI, GitHub Copilot CLI |
| จัดการโปรเจกต์ผ่าน Telegram | ❌ | ✅ `/project` |
| จัดการ Branch ผ่าน Telegram | ใช้คำสั่ง Git ด้วยตนเอง | ✅ เวิร์กโฟลว์ `/branch` |
| สร้างและสลับ Session | จำกัดเฉพาะ Claude session ที่กำลังใช้งาน | ✅ `/new`, `/switch`, `/current`, `/compact` |
| กลับมาใช้ Local CLI session ที่มีอยู่ | ❌ | ✅ |
| ใช้งาน Session ต่อเนื่องข้ามอุปกรณ์ | มีข้อจำกัด | ✅ |
| ป้องกันการแก้ไข Workspace พร้อมกัน | ❌ | ✅ ป้องกันไม่ให้หลาย Agent แก้ไขโปรเจกต์เดียวกันพร้อมกัน |
| คิวงานเมื่อ Agent กำลังทำงาน | ❌ | ✅ |
| Snapshot และ Diff ของระบบไฟล์แบบอิสระ | ❌ | ✅ |
| ดู Diff ของไฟล์แบบมีโครงสร้างใน Telegram | ❌ | ✅ |
| กรอง Secrets และ Diff ที่มีข้อมูลสำคัญ | ❌ | ✅ |
| เวิร์กโฟลว์ Git ในตัว (pull / push / commit) | ทำด้วยตนเอง | ✅ |
| รองรับหลาย Bot | ต้องรันหลายอินสแตนซ์ | ✅ จัดการด้วยเซิร์ฟเวอร์เดียว |
| การจัดการสถานะในระดับโปรเจกต์ | ❌ | ✅ |
| สถาปัตยกรรมที่ไม่ผูกกับผู้ให้บริการรายใด | ❌ | ✅ |

> **ความแตกต่างที่สำคัญ**
>
> Telegram Plugin อย่างเป็นทางการของ Claude Code เชื่อม Telegram เข้ากับ **Claude Code session ที่กำลังทำงานอยู่เพียงหนึ่ง session**
>
> **coding-agent-telegram** ทำหน้าที่เป็น **Telegram Control Plane** สำหรับจัดการโปรเจกต์, Branch, Session, เวิร์กโฟลว์ Git และ Coding Agent หลายตัว (Claude Code, Codex CLI และ GitHub Copilot CLI) ผ่านอินเทอร์เฟซเดียว

### 🏛️ สถาปัตยกรรม

#### Claude Code + Telegram Plugin

```text
Telegram
    │
    ▼
Claude Code Channel
    │
    ▼
Claude Code Session ที่กำลังทำงานอยู่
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
โปรเจกต์ • Branch • Session • คิวงาน • Git • Diff • ตัวกรอง Secrets
```

## 🚀 เริ่มต้นอย่างรวดเร็ว

### วิธีที่ A: สคริปต์ bootstrap แบบบรรทัดเดียว
```bash
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

### วิธีที่ B: ติดตั้งจาก PyPI ด้วย `pip`
```bash
pip install coding-agent-telegram
coding-agent-telegram
```

คำสั่ง `coding-agent-telegram` ที่ติดตั้งแล้วมี polling watchdog แบบเดียวกับ `./startup.sh`: จะรีสตาร์ต bot หลัง crash หรือเมื่อ Telegram heartbeat ล้าสมัย และจะหน่วงเวลาแบบ backoff ระหว่างที่ DNS หรือ network ใช้งานไม่ได้

### วิธีที่ C: รันจาก repository ที่ clone มา
```bash
git clone https://github.com/daocha/coding-agent-telegram
cd coding-agent-telegram
./startup.sh
```

### 🌐 เริ่ม Bot Server
##### ครั้งแรกแอปจะสร้างไฟล์ env และบอกว่าต้องกรอกค่าใดบ้าง
##### หลังแก้ไฟล์ env แล้ว ให้รันอีกครั้ง:
```bash
# หากคุณทำตามวิธีที่ A หรือ วิธีที่ B ให้รัน
coding-agent-telegram

# หากคุณทำตามวิธีที่ C ให้รันสิ่งนี้อีกครั้ง
./startup.sh
```

## 🎙️ [ทางเลือก] ฟีเจอร์เสียงเป็นข้อความ: เตรียมส่วนที่ OpenAI-Whisper ต้องใช้ในเครื่อง

ส่วนนี้ใช้เปิดการแปลงข้อความจากข้อความเสียง Telegram ด้วย Whisper แบบโลคัลตามตัวเลือกของคุณ ไฟล์เสียงถูกจำกัดไว้ที่สูงสุด `20 MB`

```bash
# ถ้าติดตั้งด้วย pip
coding-agent-telegram-stt-install

# ถ้าใช้งานจาก repository ที่ clone มา
./install-stt.sh
```

ค่า env ที่แนะนำ:

```text
ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true
OPENAI_WHISPER_MODEL=base
OPENAI_WHISPER_TIMEOUT_SECONDS=120
```

หมายเหตุ:

- Whisper จะดาวน์โหลดโมเดลที่เลือกโดยอัตโนมัติครั้งแรกไปยัง `~/.cache/whisper`
- หากเลือก `OPENAI_WHISPER_MODEL=turbo` การถอดข้อความจากเสียงครั้งแรกมีโอกาสหมดเวลามากขึ้น ขณะ `large-v3-turbo.pt` ยังดาวน์โหลดไม่เสร็จ
- หลังจากถอดข้อความจากเสียงแล้ว บอตจะส่งข้อความที่รู้จำได้กลับไปใน Telegram ก่อน แล้วจึงส่งต่อให้เอเจนต์ เพื่อช่วยตรวจสอบความคลาดเคลื่อนของการรู้จำ

## 🔑 ตั้งค่า Telegram

### รับ Bot Token

1. เปิด Telegram และเริ่มแชตกับ `@BotFather`
2. ส่ง `/newbot`
3. ทำตามขั้นตอนเพื่อกำหนด:
   - ชื่อที่แสดง
   - ชื่อผู้ใช้ bot ที่ลงท้ายด้วย `bot`
4. BotFather จะส่ง HTTP API token กลับมา
5. นำ token นี้ไปใส่ใน `TELEGRAM_BOT_TOKENS` ภายใน `~/.coding-agent-telegram/.env_coding_agent_telegram`

### รับ Chat ID

วิธีที่เชื่อถือได้ที่สุดคือใช้ Telegram `getUpdates` API พร้อม bot token ของคุณเอง

1. เริ่มแชตกับบอตของคุณแล้วส่งข้อความ เช่น `/start`
2. เปิด URL นี้ในเบราว์เซอร์ โดยแทนที่ `<BOT_TOKEN>`:

```text
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

3. หา object `chat` ใน JSON response
4. คัดลอกค่า `id` ที่เป็นตัวเลข
5. นำค่านี้ไปใส่ใน `ALLOWED_CHAT_IDS` ภายใน `~/.coding-agent-telegram/.env_coding_agent_telegram`

หมายเหตุ:

- สำหรับแชตส่วนตัว chat ID มักเป็นจำนวนเต็มบวก
- หาก `getUpdates` คืนค่ากลับมาเป็นค่าว่าง ให้ส่งข้อความหาบอตอีกครั้งแล้วลองใหม่

## 📨 ประเภทข้อความที่รองรับ

บอตรองรับสิ่งต่อไปนี้ในตอนนี้:

- ข้อความตัวอักษร
- รูปภาพ
- ข้อความเสียงและไฟล์เสียง เมื่อกำหนด `ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true` และติดตั้งส่วนที่ Whisper ต้องใช้ในเครื่องแล้ว
- Codex และ Claude Code รองรับทั้งข้อความและรูปภาพ ส่วน Copilot ในปัจจุบันรองรับเฉพาะข้อความเท่านั้น ยังไม่มีผู้ให้บริการรายใดรองรับวิดีโอ

## 🤖 คำสั่ง Telegram

<table>
  <tr>
    <td width="332"><code>/start [session_name]</code></td>
    <td>เริ่มงานใหม่ทั้งหมดตั้งแต่ต้น บอทจะถามชื่อเซสชันก่อน (<b>ใช้ชื่อเซสชันที่กำหนดเอง</b> แล้วพิมพ์ชื่อ หรือ <b>ใช้ชื่อเซสชันเริ่มต้น</b>) จากนั้นพาคุณเลือกผู้ให้บริการ โปรเจกต์ และบรานช์ทีละขั้นตอน แล้วจึงสร้างเซสชันใหม่ ปุ่มโปรเจกต์จะแสดงโฟลเดอร์ย่อยระดับแรกที่ไม่ซ่อนของ <code>WORKSPACE_ROOT</code> พร้อมการแบ่งหน้า หากระบุ <code>session_name</code> จะข้ามคำถามเรื่องชื่อ</td>
  </tr>
  <tr>
    <td width="332"><code>/provider</code></td>
    <td>เลือกผู้ให้บริการสำหรับเซสชันใหม่ โดยค่าที่เลือกจะถูกเก็บแยกตาม bot และ chat จนกว่าคุณจะเปลี่ยน</td>
  </tr>
  <tr>
    <td width="332"><code>/model</code></td>
    <td>เลือก model สำหรับเซสชันที่ใช้งานอยู่ จากรายการ model ของผู้ให้บริการปัจจุบัน ค่าที่เลือกจะถูกเก็บไว้กับเซสชันนั้นใน <code>state.json</code> และจะถูกใช้ทุกครั้งที่ resume เซสชันนั้น การเริ่มเซสชันใหม่ (<code>/new</code>, <code>/switch</code> ไปยังเซสชันใหม่ หรือ <code>/compact</code>) จะรีเซ็ตกลับไปเป็น model เริ่มต้นที่ผู้ให้บริการกำหนดไว้เสมอ</td>
  </tr>
  <tr>
    <td width="332"><code>/model &lt;model_id&gt;</code></td>
    <td>ตั้งค่า model id ที่ไม่อยู่ในรายการที่คัดสรรไว้ หากยังไม่ใช่ตัวเลือกที่รู้จัก บอตจะทดสอบกับ CLI ด้วยการเรียกแบบ read-only ที่ใช้ทิ้งเพื่อยืนยันก่อนว่า id นั้นใช้ได้จริงก่อนจะบันทึก หาก CLI ปฏิเสธ ข้อความ error จะถูกส่งกลับมาในแชทและจะไม่มีการบันทึกใดๆ</td>
  </tr>
  <tr>
    <td width="332"><code>/project &lt;project_folder&gt;</code></td>
    <td>ตั้งค่าโฟลเดอร์ project ปัจจุบัน หากโฟลเดอร์ยังไม่มี แอปจะสร้างและทำเครื่องหมายว่า trusted หากมีอยู่แล้วแต่ยัง untrusted แอปจะถามยืนยัน trust ก่อน</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;new_branch&gt;</code></td>
    <td>เตรียมหรือสลับ branch สำหรับ project ปัจจุบัน หาก branch มีอยู่แล้ว บอตจะถือ branch นั้นเป็น source candidate หากยังไม่มี บอตจะใช้ default branch ของ repository เป็น source candidate</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;origin_branch&gt; &lt;new_branch&gt;</code></td>
    <td>เตรียมหรือสลับ branch โดยใช้ <code>&lt;origin_branch&gt;</code> เป็น source candidate สำหรับทั้งสองรูปแบบ บอตจะแสดงเฉพาะ source choices ที่มีอยู่จริงเท่านั้น: <code>local/&lt;branch&gt;</code> และ <code>origin/&lt;branch&gt;</code> หากมีเพียงตัวเดียวก็จะแสดงเพียงตัวนั้น หากไม่มีเลย บอตจะแจ้งว่าไม่พบ branch source</td>
  </tr>
  <tr>
    <td width="332"><code>/current</code></td>
    <td>แสดง เซสชันที่ใช้งานอยู่ ของ bot และ chat ปัจจุบัน</td>
  </tr>
  <tr>
    <td><code>/status</code></td>
    <td>แสดงปริมาณการใช้โควตาของแต่ละ provider: เปอร์เซ็นต์การใช้งานแบบ 5 ชั่วโมงและรายสัปดาห์ พร้อมเวลารีเซ็ต ไม่มีการเรียก API แบบมีค่าใช้จ่ายเลย: Codex เป็นการสอบถามในเครื่องแบบฟรีเสมอ ส่วนตัวเลขของ Claude จะถูกนำมาใช้ซ้ำจากการใช้งาน Claude จริงล่าสุดผ่าน bot เท่านั้น แสดงเป็น "ตรวจพบล่าสุดเมื่อ X ที่แล้ว" (ใช้ได้เฉพาะบัญชี Pro/Max ที่ล็อกอินผ่าน OAuth เท่านั้น) ทั้งสองช่วงเวลาจะถูกติดตามแยกกัน หากช่วงใดช่วงหนึ่งผ่านเวลารีเซ็ตไปแล้ว (หรือยังไม่เคยถูกตรวจพบเลย) ก็จะแสดงเป็น N/A จนกว่าการใช้งาน Claude ครั้งถัดไปจะอัปเดตข้อมูล แม้ว่าอีกช่วงเวลาหนึ่งจะยังมีข้อมูลล่าสุดอยู่ก็ตาม ส่วน Copilot ไม่มี API ที่รองรับสำหรับข้อมูลนี้ จึงรายงานว่าไม่พร้อมใช้งาน</td>
  </tr>
  <tr>
    <td width="332"><code>/new [session_name]</code></td>
    <td>สร้างเซสชันใหม่สำหรับ project ปัจจุบัน หากไม่ระบุชื่อ บอตจะใช้รหัสเซสชันจริง หากยังไม่มีผู้ให้บริการ, project หรือ branch บอตจะพาคุณไปยังขั้นตอนที่ขาดอยู่</td>
  </tr>
  <tr>
    <td width="332"><code>/switch</code></td>
    <td>แสดงเซสชันล่าสุด โดยเรียงจากใหม่ไปเก่า รายการนี้รวมทั้งเซสชันที่ bot ดูแลและ local Codex/Copilot/Claude Code CLI เซสชันของ project ปัจจุบัน</td>
  </tr>
  <tr>
    <td width="332"><code>/switch page &lt;number&gt;</code></td>
    <td>แสดงหน้าถัดไปของเซสชันที่จัดเก็บไว้</td>
  </tr>
  <tr>
    <td width="332"><code>/switch &lt;session_id&gt;</code></td>
    <td>สลับไปยังเซสชันที่ระบุด้วย ID หากเลือก local CLI เซสชัน บอตจะ import เข้าสู่ state แล้วทำงานต่อจากตรงนั้น</td>
  </tr>
  <tr>
    <td width="332"><code>/compact</code></td>
    <td>สร้างเซสชันแบบย่อใหม่จากเซสชันที่กำลังใช้งาน แล้วสลับไปที่เซสชันนั้น</td>
  </tr>
  <tr>
    <td width="332"><code>/commit &lt;git commands&gt;</code></td>
    <td>รันคำสั่งที่เกี่ยวข้องกับ <code>git commit</code> ซึ่งผ่านการตรวจสอบแล้วภายใน project ของเซสชันที่ใช้งานอยู่ ใช้ได้เมื่อ <code>ENABLE_COMMIT_COMMAND=true</code> เท่านั้น คำสั่ง Git ที่มีการแก้ไขต้องใช้ project ที่ trusted</td>
  </tr>
  <tr>
    <td width="332"><code>/diff</code></td>
    <td>แสดงรายชื่อไฟล์ที่เปลี่ยนใน project ของเซสชันที่ใช้งานอยู่ โดยแยกไฟล์ที่ติดตามอยู่กับไฟล์ที่ยังไม่ได้ติดตามออกจากกัน ไฟล์ที่ติดตามอยู่จะมีปุ่ม inline สำหรับเปิด diff ของแต่ละไฟล์</td>
  </tr>
  <tr>
    <td width="332"><code>/pull</code></td>
    <td>Git pull จาก <code>origin</code> สำหรับ branch ของเซสชันที่ใช้งานอยู่หลังจากยืนยันแล้ว และ bot จะรีเฟรช default branch ให้ด้วยเมื่อเกี่ยวข้อง</td>
  </tr>
  <tr>
    <td width="332"><code>/push</code></td>
    <td>Git push ไปยัง <code>origin &lt;branch&gt;</code> สำหรับ เซสชันที่ใช้งานอยู่ ปัจจุบัน โดยบอตจะขอการยืนยันก่อน push</td>
  </tr>
  <tr>
    <td width="332"><code>/log</code></td>
    <td>แสดง Git commit 5 รายการล่าสุดของ project ในเซสชันที่ใช้งานอยู่</td>
  </tr>
  <tr>
    <td width="332"><code>/reset</code></td>
    <td>เลือก default/current branch จาก local หรือ <code>origin</code> แล้วจึงยืนยัน <code>git reset --hard</code> โดยจะ pull เป้าหมาย remote ก่อน</td>
  </tr>
  <tr>
    <td width="332"><code>/abort</code></td>
    <td>ยกเลิก การรันของเอเจนต์ ปัจจุบันของ project นี้ หากมี คำถามที่เข้าคิว รออยู่ บอตจะถามว่าจะให้ประมวลผลต่อหรือไม่</td>
  </tr>
</table>

<h2>⚙️ ตัวแปรสภาพแวดล้อม</h2>

<h3>ตำแหน่งไฟล์ env หลัก:</h3>

<table>
  <tr>
    <td><code>CODING_AGENT_TELEGRAM_ENV_FILE</code></td>
    <td>ใช้สิ่งนี้หากต้องการให้แอปชี้ไปยังไฟล์ env ที่กำหนดเอง</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/.env_coding_agent_telegram</code></td>
    <td>ตำแหน่งไฟล์ env เริ่มต้น</td>
  </tr>
  <tr>
    <td><code>./.env_coding_agent_telegram</code></td>
    <td>จะใช้ก็ต่อเมื่อไฟล์ local นี้มีอยู่แล้วเท่านั้น</td>
  </tr>
</table>

<h3>จำเป็น</h3>

<table>
  <tr>
    <td width="332"><code>WORKSPACE_ROOT</code></td>
    <td>โฟลเดอร์หลักที่เก็บโฟลเดอร์โปรเจกต์ของคุณ</td>
  </tr>
  <tr>
    <td width="332"><code>TELEGRAM_BOT_TOKENS</code></td>
    <td>Telegram bot tokens แบบคั่นด้วย comma</td>
  </tr>
  <tr>
    <td width="332"><code>ALLOWED_CHAT_IDS</code></td>
    <td>Telegram private chat IDs แบบคั่นด้วย comma ที่ได้รับอนุญาตให้ใช้บอต</td>
  </tr>
</table>

<h3>การตั้งค่าทั่วไป</h3>

<table>
  <tr>
    <td width="332"><code>APP_LOCALE</code></td>
    <td>ภาษา UI สำหรับข้อความของบอตและคำอธิบายคำสั่งที่ใช้ร่วมกัน ค่าที่รองรับ: <code>en</code>, <code>de</code>, <code>fr</code>, <code>ja</code>, <code>ko</code>, <code>nl</code>, <code>th</code>, <code>vi</code>, <code>zh-CN</code>, <code>zh-HK</code>, <code>zh-TW</code></td>
  </tr>
  <tr>
    <td><code>DEFAULT_AGENT_PROVIDER</code></td>
    <td>ผู้ให้บริการเริ่มต้นสำหรับเซสชันใหม่: <code>codex</code>, <code>copilot</code> หรือ <code>claude</code> ค่าเริ่มต้น: <code>codex</code></td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_BIN</code></td>
    <td>คำสั่งที่ใช้เรียก Codex CLI. แอปจะพยายามตรวจหาเส้นทางของ Codex ที่ติดตั้งอยู่ในเครื่องโดยอัตโนมัติระหว่างการเริ่มต้น <code>.env_coding_agent_telegram</code> หรือสามารถใช้ <code>which codex</code> เพื่อดูเส้นทางได้</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_BIN</code></td>
    <td>คำสั่งที่ใช้เรียก Copilot CLI. แอปจะพยายามตรวจหาเส้นทางของ Copilot ที่ติดตั้งอยู่ในเครื่องโดยอัตโนมัติระหว่างการเริ่มต้น <code>.env_coding_agent_telegram</code> หรือสามารถใช้ <code>which copilot</code> เพื่อดูเส้นทางได้</td>
  </tr>
  <tr>
    <td><code>CLAUDE_BIN</code></td>
    <td>คำสั่งที่ใช้เรียก Claude Code CLI. แอปจะพยายามตรวจหาเส้นทางของ Claude ที่ติดตั้งอยู่ในเครื่องโดยอัตโนมัติระหว่างการเริ่มต้น <code>.env_coding_agent_telegram</code> หรือสามารถใช้ <code>which claude</code> เพื่อดูเส้นทางได้</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL</code></td>
    <td>กำหนด model ของ Codex เพิ่มเติมได้แบบ optional หากปล่อยว่างจะใช้ model เริ่มต้นของ Codex CLI ตัวอย่าง: <code>gpt-5.4</code> <a href="https://developers.openai.com/codex/models" target="_blank">OpenAI Codex/OpenAI models</a></td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL</code></td>
    <td>กำหนด model ของ Copilot เพิ่มเติมได้แบบ optional หากปล่อยว่างจะใช้ model เริ่มต้นของ Copilot CLI ตัวอย่าง: <code>gpt-5.4</code>, <code>claude-sonnet-4.6</code> <a href="https://docs.github.com/en/copilot/reference/ai-models/supported-models" target="_blank">GitHub Copilot supported models</a></td>
  </tr>
  <tr>
    <td><code>CLAUDE_MODEL</code></td>
    <td>กำหนด model ของ Claude Code เพิ่มเติมได้แบบ optional หากปล่อยว่างจะใช้ model เริ่มต้นของ Claude Code CLI ตัวอย่าง: <code>sonnet</code>, <code>opus</code>, <code>haiku</code> <a href="https://code.claude.com/docs/en/model-config" target="_blank">Claude Code model configuration</a></td>
  </tr>
  <tr>
    <td><code>CODEX_MODEL_CHOICES</code></td>
    <td>รายการ model ที่คั่นด้วยคอมมา ซึ่งคำสั่ง <code>/model</code> จะแสดงให้เลือกสำหรับ Codex หากไม่ได้ตั้งค่า จะใช้ค่าจาก <code>.env.example</code> ที่มาพร้อมโปรแกรม</td>
  </tr>
  <tr>
    <td><code>COPILOT_MODEL_CHOICES</code></td>
    <td>รายการ model ที่คั่นด้วยคอมมา ซึ่งคำสั่ง <code>/model</code> จะแสดงให้เลือกสำหรับ Copilot หากไม่ได้ตั้งค่า จะใช้ค่าจาก <code>.env.example</code> ที่มาพร้อมโปรแกรม</td>
  </tr>
  <tr>
    <td><code>CLAUDE_MODEL_CHOICES</code></td>
    <td>รายการ model ที่คั่นด้วยคอมมา ซึ่งคำสั่ง <code>/model</code> จะแสดงให้เลือกสำหรับ Claude Code หากไม่ได้ตั้งค่า จะใช้ค่าจาก <code>.env.example</code> ที่มาพร้อมโปรแกรม; หากไม่พบเทมเพลต จะใช้ <code>sonnet,opus,fable,haiku</code></td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_APPROVAL_POLICY</code></td>
    <td>approval policy ที่ส่งให้ Codex ทุกครั้งที่รัน (<code>-c approval_policy=…</code>) โดยจะ override <code>~/.codex/config.toml</code> ค่าเริ่มต้น: <code>on-request</code> ซึ่งจะให้ Codex ขอ escalation เกินกว่า sandbox ได้ ซึ่งจะถูกตัดสินโดย <code>approvals_reviewer</code> ใน Codex config ของคุณ แอปนี้ไม่เคยส่งต่อ approval prompt ไปที่ Telegram ถ้าไม่ได้ตั้งค่า reviewer จะไม่มีใครอนุมัติคำขอ ดังนั้น action ที่ถูกบล็อกจึงยังล้มเหลวอยู่ <code>never</code> หมายความว่า Codex จะไม่ <i>ขอ</i> สิทธิ์เกินกว่า sandbox เลย ดังนั้นทุกอย่างที่ sandbox บล็อกจะล้มเหลวทันที ทั้งสองค่า <b>ไม่ได้</b> ปลดข้อจำกัดใดๆ ของ sandbox ดู <i>"ทำไม Codex ถึงสร้าง branch…"</i> ใน FAQ</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SANDBOX_MODE</code></td>
    <td>sandbox mode ที่ส่งให้ Codex ทุกครั้งที่รัน (<code>-c sandbox_mode=…</code>) โดยจะ override <code>~/.codex/config.toml</code> เลือกได้หนึ่งค่าจาก <code>read-only</code>, <code>workspace-write</code>, <code>danger-full-access</code> ค่าเริ่มต้น: <code>workspace-write</code>: อนุญาตให้เขียนได้เฉพาะภายในโฟลเดอร์ project และโฟลเดอร์ชั่วคราว; <code>.git</code> ยังคงเป็นแบบอ่านอย่างเดียว และปิดการเข้าถึง network การสร้าง session ใหม่จะรันด้วย <code>read-only</code> เสมอ ไม่ว่าค่านี้จะตั้งไว้อย่างไร</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SKIP_GIT_REPO_CHECK</code></td>
    <td>หากเปิดไว้ จะข้ามการตรวจ trusted-repo ของ Codex เสมอ</td>
  </tr>
  <tr>
    <td><code>CLAUDE_PERMISSION_MODE</code></td>
    <td>Permission mode ที่ส่งให้ Claude Code เลือกได้จาก <code>default</code>, <code>acceptEdits</code>, <code>plan</code>, <code>auto</code>, <code>dontAsk</code>, <code>bypassPermissions</code>, <code>manual</code> ค่าเริ่มต้น: <code>bypassPermissions</code> (ทำงานอัตโนมัติเต็มรูปแบบ เนื่องจากไม่มี terminal แบบ interactive ให้ยืนยัน prompt)</td>
  </tr>
  <tr>
    <td><code>CLAUDE_ALLOWED_TOOLS</code></td>
    <td>allowlist ของ tools สำหรับ Claude Code แบบคั่นด้วย comma โดยใช้ syntax กฎ permission ของ Claude Code ตัวอย่าง: <code>Read,Edit,Bash(git *)</code></td>
  </tr>
  <tr>
    <td><code>CLAUDE_DISALLOWED_TOOLS</code></td>
    <td>denylist ของ tools สำหรับ Claude Code แบบคั่นด้วย comma ตัวอย่าง: <code>Bash(rm *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_COMMIT_COMMAND</code></td>
    <td>เปิดใช้งานคำสั่ง Telegram <code>/commit</code> ค่าเริ่มต้น: <code>false</code></td>
  </tr>
  <tr>
    <td width="332"><code>AGENT_HARD_TIMEOUT_SECONDS</code></td>
    <td>ฮาร์ดไทม์เอาต์สำหรับ การรันของเอเจนต์ หนึ่งครั้ง ค่าเริ่มต้น: <code>0</code> (ปิดใช้งาน)</td>
  </tr>
  <tr>
    <td width="332"><code>LONG_GAP_WARNING_ENABLED</code></td>
    <td>ก่อน resume session ที่ idle มาสักพัก <em>และ</em> สะสม context มากพอที่การประมวลผลใหม่จะมีต้นทุนสูง จะเตือนว่า prompt cache ของ provider น่าจะหมดอายุแล้ว — พร้อมปุ่มให้เลือก compact ก่อน หรือดำเนินการต่อเลย ค่าเริ่มต้น: <code>true</code> ดู FAQ ด้านล่าง</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_LONG_GAP_SECONDS</code></td>
    <td>ค่า threshold ของช่วง idle (วินาที) ก่อนที่คำเตือนจะทำงานสำหรับ session ของ Claude Code ค่าเริ่มต้น: <code>3600</code> (1 ชั่วโมง ตรงกับช่วง extended prompt-cache ของ Claude Code)</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_LONG_GAP_SECONDS</code></td>
    <td>ค่า threshold ของช่วง idle (วินาที) ก่อนที่คำเตือนจะทำงานสำหรับ session ของ Codex ค่าเริ่มต้น: <code>3600</code> (1 ชั่วโมง เท่ากับ Claude เนื่องจาก OpenAI ไม่มีเอกสารระบุตัวเลข cache หมดอายุแบบอิงตาม idle สำหรับ Codex และ cache ของ Codex เองก็มักจะอยู่ได้สั้นกว่า Claude อยู่แล้ว การตั้งให้เท่ากับ threshold ของ Claude จึงไม่เสียความแม่นยำ — และยังจับคู่กับ size gate เพื่อไม่ให้ session เล็กๆ มากวนใจด้วย)</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_LONG_GAP_SECONDS</code></td>
    <td>ค่า threshold ของช่วง idle (วินาที) ก่อนที่คำเตือนจะทำงานสำหรับ session ของ Copilot ค่าเริ่มต้น: <code>0</code> (ปิดใช้งาน) เอกสารของ GitHub เองระบุว่า Copilot CLI ไม่มี inactivity timeout และมันจะ auto-compact context ของตัวเองอยู่แล้วโดยธรรมชาติ (ที่ระดับการใช้งานประมาณ 80-95%) ตรงนี้จึงไม่มีความเสี่ยงจาก idle ที่ต้องเตือน จึงปล่อยให้เป็นหน้าที่ของกลไกของ Copilot เองแทนที่จะสมมติ API ที่ไม่มีอยู่จริง ตั้งค่าเป็นตัวเลขบวกได้ถ้าต้องการให้มีการแจ้งเตือนแบบ idle สำหรับ Copilot เช่นกัน</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_TEXT_FILE_MAX_BYTES</code></td>
    <td>ขนาดไฟล์สูงสุดที่บอตจะอ่านเป็นข้อความเพื่อสร้าง สแนปช็อตก่อนและหลังการรัน สำหรับ diff ของแต่ละ run ค่าเริ่มต้น: <code>200000</code></td>
  </tr>
  <tr>
    <td width="332"><code>MAX_TELEGRAM_MESSAGE_LENGTH</code></td>
    <td>ขนาดข้อความสูงสุดก่อนที่แอปจะแบ่งการตอบกลับ ค่าเริ่มต้น: <code>3000</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SENSITIVE_DIFF_FILTER</code></td>
    <td>ซ่อน diff สำหรับไฟล์ที่มีข้อมูลอ่อนไหว ค่าเริ่มต้น: <code>true</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SECRET_SCRUB_FILTER</code></td>
    <td>ปิดบัง tokens, keys, ค่า <code>.env</code>, certificates และข้อมูลลักษณะคล้ายความลับก่อนส่งไปยัง Telegram ค่าเริ่มต้น: <code>true</code> (แนะนำอย่างยิ่ง)</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_INCLUDE_PATH_GLOBS</code></td>
    <td>บังคับรวม path ที่ตรงเงื่อนไขเข้าใน diff ตัวอย่าง: <code>.github/*,.profile.test,.profile.prod</code></td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_EXCLUDE_PATH_GLOBS</code></td>
    <td>เพิ่มกฎยกเว้น diff เพิ่มเติมทับบนค่าเริ่มต้นของแพ็กเกจ ตัวอย่าง: <code>.*,personal/*,sensitive*.txt</code> หมายเหตุ: <code>.*</code> จะตรงกับ path ที่ซ่อนอยู่ รวมถึงไฟล์ใน ไดเรกทอรีที่ซ่อนอยู่</td>
  </tr>
</table>








<h3>เสียงเป็นข้อความ</h3>

<table>
  <tr>
    <td width="332"><code>ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT</code></td>
    <td>ค่าเริ่มต้น: <code>false</code> หากเป็น <code>true</code> จะเปิดใช้การรู้จำข้อความเสียงและไฟล์เสียง ระบบจะตรวจสอบไบนารีหรือไลบรารีที่จำเป็น และแจ้งให้ผู้ใช้ติดตั้งหากยังขาดอยู่</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_MODEL</code></td>
    <td>โมเดลสำหรับ Whisper STT ค่าเริ่มต้น: <code>base</code><br />โมเดลที่ใช้ได้: <code>tiny</code> ประมาณ <code>72 MB</code>, <code>base</code> ประมาณ <code>139 MB</code>, <code>large-v3-turbo</code> ประมาณ <code>1.5 GB</code><br />โมเดลจะถูกดาวน์โหลดอัตโนมัติเมื่อคุณส่งข้อความเสียงครั้งแรก แนะนำให้ใช้ <code>base</code> สำหรับการใช้งานทั่วไป หากต้องการความแม่นยำและคุณภาพที่ดีขึ้นสามารถลอง <code>turbo</code> ได้</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_TIMEOUT_SECONDS</code></td>
    <td>ค่าเริ่มต้น: <code>120</code> ระยะหมดเวลาของกระบวนการ STT โดยทั่วไปการประมวลผลเร็วพออยู่แล้ว แต่หากเลือก <code>turbo</code> การส่งข้อความเสียงครั้งแรกอาจใช้เวลานานเกินกำหนดระหว่างดาวน์โหลดโมเดล ขึ้นอยู่กับความเร็วอินเทอร์เน็ตของคุณ</td>
  </tr>
</table>

<h3>สถานะและบันทึก</h3>

<table>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json</code></td>
    <td>ไฟล์สถานะเซสชันหลัก</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json.bak</code></td>
    <td>ไฟล์สำรองของสถานะ</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/logs</code></td>
    <td>ไดเรกทอรีบันทึก</td>
  </tr>
</table>

ตัวอย่าง:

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

## 🧠 การจัดการเซสชัน

เซสชันถูกแยกตาม:

- Telegram bot
- Telegram chat

ดังนั้นบัญชี Telegram เดียวกันสามารถใช้หลาย bot ได้โดยไม่ทำให้เซสชันปะปนกัน

ตัวอย่าง:

- Bot A + chat ของคุณ -> งาน backend
- Bot B + chat ของคุณ -> งาน frontend
- Bot C + chat ของคุณ -> งาน infra

เซสชันที่ใช้งานอยู่ ยังผูกกับสิ่งต่อไปนี้ด้วย:

- โฟลเดอร์โปรเจ็กต์
- ผู้ให้บริการ
- ชื่อ branch หากมี

<details>
<summary><b>แต่ละเซสชันจะเก็บข้อมูล:</b></summary>

- ชื่อเซสชัน
- โฟลเดอร์โปรเจ็กต์
- ชื่อ branch
- ผู้ให้บริการ
- timestamps
- การเลือก เซสชันที่ใช้งานอยู่ ภายใต้ขอบเขต bot/chat นั้น
</details>

### 🔓 ล็อกการทำงานพร้อมกันของเวิร์กสเปซ

จะมี การรันของเอเจนต์ ที่ active ได้พร้อมกันเพียงหนึ่งตัวต่อ **โฟลเดอร์โปรเจ็กต์** ไม่ว่า chat หรือ Telegram bot ตัวใดจะเป็นผู้เริ่มก็ตาม

- **โปรเจ็กต์กำลังถูกใช้งาน**: ใน workspace นั้นมี การรันของเอเจนต์ ทำงานอยู่แล้ว
- **เอเจนต์กำลังทำงานอยู่**: run ตัวนั้นยังประมวลผลคำขอปัจจุบันไม่เสร็จ

บอตบังคับกติกานี้เพื่อไม่ให้มีสอง agent เขียนลง workspace เดียวกันพร้อมกัน ช่วยลดการแก้ไขชนกันและลดโอกาสข้อมูลเสียหาย

หากมีข้อความเข้ามาในขณะที่ project เดียวกันกำลังมี agent ทำงานอยู่ บอตจะตอบทันทีว่า:

> ⏳ มี agent กำลังทำงานอยู่บน project นี้แล้ว โปรดรอให้เสร็จก่อน

lock นี้อยู่ในหน่วยความจำ ไม่ได้เก็บลงดิสก์ จึงถูกปล่อยอัตโนมัติเมื่อ agent ทำงานเสร็จ ล้มเหลว หรือ server รีสตาร์ต

### คำถามจาก Claude

Claude ใช้คำขอ `AskUserQuestion` แบบมีโครงสร้างเพื่อแสดงตัวเลือกใน Telegram โดยรองรับหลายคำถามและการเลือกหลายคำตอบ เลือกคำตอบแล้วกด **ส่งคำตอบ** หรือพิมพ์คำตอบหรือคำถามใหม่ ข้อความที่พิมพ์จะถูกส่งกลับไปยังคำขอของ Claude ที่กำลังรอทันที แทนที่จะเข้าคิวต่อท้ายคำขอนั้น การยกเลิกจะปิดคำถาม ส่วน `/abort` จะหยุดการทำงาน ปุ่มจะหมดอายุเมื่อคำขอสิ้นสุดหรือบอตเริ่มทำงานใหม่

ข้อความทั่วไปและรายการลำดับเลขของ Claude จะไม่สร้างปุ่ม Codex และ Copilot ยังคงใช้ปุ่มลัดตอบกลับที่ตรวจจับจากข้อความตามเดิม ปุ่มเหล่านี้เป็นทางเลือกและไม่ขัดขวางคำถามต่อเนื่องที่ผู้ใช้พิมพ์

ฟีเจอร์นี้ใช้โปรโตคอลควบคุม `stream-json` แบบสองทิศทางของ Claude CLI ซึ่ง Agent SDK ก็ใช้เช่นกัน โดยไม่เพิ่มการพึ่งพา SDK หรือเปลี่ยนข้อกำหนดเวอร์ชัน Python ทดสอบการจับมือเชื่อมต่อกับ Claude Code 2.1.284 แล้ว โปรดอัปเดต Claude Code ให้เป็นเวอร์ชันล่าสุด การตั้งค่า `dontAsk` หรือห้ามใช้ `AskUserQuestion` จะปิดคำถามแบบมีโครงสร้าง บอตจะไม่เขียนทับการตั้งค่าสิทธิ์เหล่านี้

### 💬 คำถามที่เข้าคิว

หาก project ปัจจุบันมี การรันของเอเจนต์ ทำงานอยู่แล้ว ข้อความตัวอักษรที่ส่งมาภายหลังจะไม่ถูกปฏิเสธ แต่จะถูกนำไปเข้าคิวแทน

- คำถามใหม่จะถูกต่อท้ายในไฟล์ queued-questions บนดิสก์
- agent ปัจจุบันยังคงทำงานกับคำขอเดิมต่อไป
- เมื่อ run นั้นจบแบบปกติ บอตจะเริ่มประมวลผลคำถามในคิวโดยอัตโนมัติ

หาก run ปัจจุบันถูก abort และยังมี คำถามที่เข้าคิว เหลืออยู่ บอตจะไม่ทำต่ออัตโนมัติ แต่จะถามว่าต้องการประมวลผลคำถามที่เหลือต่อหรือไม่ แบบรวมกันหรือทีละข้อ

## ⚠️ Diff (การเปลี่ยนไฟล์)

_ในแต่ละ การรันของเอเจนต์ บอตจะสร้าง สแนปช็อตก่อนและหลังการรัน แบบเบาของโปรเจกต์ด้วย เพื่อสรุปไฟล์ที่เปลี่ยนและส่ง diff กลับไปยัง Telegram ได้ สแนปช็อต นี้ถูกสร้างโดยตัวบอตเอง ไม่ใช่โดย Codex, Copilot หรือ Claude Code._

**สิ่งที่ควรรู้เกี่ยวกับ สแนปช็อต:**

- แอปจะสแกน ไดเรกทอรีโปรเจ็กต์ ก่อนและหลังการรัน
- สำหรับไฟล์ข้อความทั่วไป แอปจะใช้ diff จาก สแนปช็อต ของ run นั้นก่อน diff เทียบกับ git head
- โฟลเดอร์การพึ่งพา แคช และรันไทม์ที่พบบ่อยจะถูกข้ามเช่นกัน
- ไฟล์ binary และไฟล์ที่ใหญ่กว่า `SNAPSHOT_TEXT_FILE_MAX_BYTES` จะไม่ถูกอ่านเป็นข้อความ
- สำหรับโปรเจกต์ขนาดใหญ่มาก การสแกนเพิ่มนี้อาจเพิ่มภาระด้าน I/O และ memory ได้อย่างเห็นได้ชัด
- หาก สแนปช็อต ไม่สามารถแทนไฟล์เป็นข้อความได้ แอปจะ fallback ไปใช้ `git diff` เมื่อทำได้
- สำหรับไฟล์ขนาดใหญ่หรือไม่ใช่ข้อความ diff อาจถูกละไว้และแทนด้วยข้อความสั้น ๆ

กฎการยกเว้น สแนปช็อต อยู่ในทรัพยากรของแพ็กเกจ:

- `src/coding_agent_telegram/resources/snapshot_excluded_dir_names.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_dir_globs.txt`
- `src/coding_agent_telegram/resources/snapshot_excluded_file_globs.txt`

คุณสามารถ override ค่าเหล่านี้ในไฟล์ env ได้โดยไม่ต้องแก้ package ที่ติดตั้งอยู่:

- `SNAPSHOT_INCLUDE_PATH_GLOBS`
  บังคับรวม path ที่ตรงเงื่อนไขเข้าไปใน diff
  ตัวอย่าง: `.github/*,.profile.test,.profile.prod`

- `SNAPSHOT_EXCLUDE_PATH_GLOBS`
  เพิ่มกฎยกเว้น diff เพิ่มเติมทับบนค่าเริ่มต้นของ package
  ตัวอย่าง: `.*,personal/*,sensitive*.txt`
  หมายเหตุ: `.*` จะตรงกับ path ที่ซ่อนอยู่ รวมถึงไฟล์ใน ไดเรกทอรีที่ซ่อนอยู่

หาก include และ exclude ตรงพร้อมกัน include จะมีผลก่อน

## 🌿 พฤติกรรมของ Branch

บอตถือว่า project และ branch เป็นชุดเดียวกัน

- การเลือก project จะไม่แอบเลือก branch ที่ไม่เกี่ยวข้องให้อัตโนมัติ
- หากต้องใช้ branch บอตจะถามให้คุณเลือก
- เมื่อมีการแสดงข้อมูล branch ในข้อความที่เกี่ยวกับเซสชัน จะโชว์ project และ branch ควบคู่กัน

เมื่อคุณสร้างหรือสลับ branch บอตจะพาคุณเลือก source อย่างชัดเจน:

- <code>local/&lt;branch&gt;</code> คือใช้ local branch เป็นต้นทาง
- <code>origin/&lt;branch&gt;</code> คืออัปเดตจาก remote branch ก่อน แล้วค่อยสลับ

ถ้าบอตพบว่า branch ที่เก็บไว้ในเซสชันไม่ตรงกับ branch ปัจจุบันของ repository บอตจะไม่ทำต่อแบบเดาสุ่ม แต่จะถามว่าต้องการใช้ branch ใด:

- ใช้ branch ที่เก็บไว้ในเซสชัน
- ใช้ branch ปัจจุบันของ repository

หาก source branch ที่คุณต้องการหายไป บอตจะเสนอ fallback source ตาม default branch และ current branch แทนที่จะปล่อยให้คุณเจอ Git error ตรง ๆ

## 🔐 พฤติกรรม trust ของ Git

- โฟลเดอร์ที่มีอยู่เดิมจะอิงตาม `CODEX_SKIP_GIT_REPO_CHECK`
- โฟลเดอร์ที่สร้างผ่าน `/project <name>` จะถูกทำเครื่องหมาย trusted โดยแอปนี้
- โฟลเดอร์เดิมที่เลือกผ่าน `/project <name>` จะยังคงเป็น untrusted จนกว่าคุณจะยืนยัน trust ใน Telegram
- ดังนั้นโฟลเดอร์โปรเจกต์ที่สร้างใหม่จึงใช้งานได้ทันที
- สามารถปิด `/commit` ได้ทั้งหมดด้วย `ENABLE_COMMIT_COMMAND`
- การทำ `/commit` ที่มีการแก้ไขจริงจะอนุญาตเฉพาะกับ trusted project เท่านั้น

## 🪵 บันทึก

log จะถูกเขียน **ทั้งไปที่ stdout และไฟล์ log แบบหมุนเวียน** ใต้ path นี้:

- `~/.coding-agent-telegram/logs` (หมุนเมื่อถึง 10 MB และเก็บสำรอง 3 ชุด)

> **หมายเหตุ:** ถ้าคุณดู terminal ไปพร้อมกับ tail ไฟล์ log ข้อความแต่ละอันจะปรากฏสองครั้ง นี่เป็นพฤติกรรมปกติ ควรดูอย่างใดอย่างหนึ่ง ไม่ใช่ทั้งสองพร้อมกัน

<details>
<summary><b>เหตุการณ์ที่มักถูกบันทึก</b></summary>

- การเริ่มต้น bot และเริ่ม polling
- การเลือก project
- การสร้างเซสชัน
- การสลับเซสชัน
- การรายงาน เซสชันที่ใช้งานอยู่
- การรันงานแบบปกติ (รวม audit log line ที่มี prompt แบบตัดทอน)
- การแทนที่เซสชันหลัง resume ล้มเหลว
- warnings และ runtime errors
</details>

## 🗂️ โครงสร้างโปรเจกต์

- `src/coding_agent_telegram/`
  โค้ดหลักของแอปพลิเคชัน

- `tests/`
  ชุดทดสอบ

- `startup.sh`
  entrypoint สำหรับ bootstrap และ startup แบบ local

- `src/coding_agent_telegram/resources/.env.example`
  template สภาพแวดล้อมหลักที่ใช้ทั้งตอนเริ่มจาก repo และตอนติดตั้งเป็น package

- `pyproject.toml`
  การตั้งค่า แพ็กเกจจิง และ dependencies

## 📦 การกำหนดเวอร์ชัน release

เวอร์ชันของ package ถูก derive จาก Git tags

- TestPyPI/testing: `v2026.3.26.dev1`
- PyPI prerelease: `v2026.3.26rc1`
- PyPI stable: `v2026.3.26`

## ❓ FAQ / การแก้ปัญหา

<details>
<summary><b>ทำไม Codex ถึงสร้าง branch, commit หรือรัน Gradle/SwiftPM จาก Telegram ไม่ได้ ทั้งที่ <code>codex</code> ใน terminal ของฉันทำได้?</b></summary>

เพราะแอปนี้รัน Codex ด้วย policy ที่กำหนดตายตัว ซึ่งในทางปฏิบัติเข้มงวดกว่า terminal ของคุณ แม้ว่าตัว sandbox จะเหมือนกันก็ตาม

ทุกครั้งที่รัน Codex แอปนี้จะส่ง `-c approval_policy=$CODEX_APPROVAL_POLICY -c sandbox_mode=$CODEX_SANDBOX_MODE` ซึ่งจะ **override** ค่าใดๆ ที่อยู่ใน `~/.codex/config.toml` ค่าเริ่มต้นคือ `on-request` และ `workspace-write`

**`workspace-write` อนุญาตอะไรบ้าง**

| | อนุญาตหรือไม่ |
|---|---|
| อ่านไฟล์ใดก็ได้ | ได้ |
| เขียนภายในโฟลเดอร์ project, `/tmp`, `$TMPDIR` | ได้ |
| เขียนลง `.git` ใน project (สร้าง branch, commit, `git worktree add`) | **ไม่ได้**, `.git` เป็นแบบอ่านอย่างเดียว |
| เขียนลง `.codex`, `.agents` ใน project | ไม่ได้ |
| เขียนที่ใดก็ได้ใต้โฟลเดอร์ home ของคุณ (เช่น `~/.gradle`, `~/Library/Caches`, `~/.cache`, `~/.pyenv/shims`) | ไม่ได้ |
| การเข้าถึง network รวมถึง local socket | ไม่ได้ |

**`never` หมายความว่าอะไร**

`never` **ไม่ได้** หมายความว่า "ไม่มีวันถูกบล็อก" แต่หมายความว่า Codex ไม่ได้รับอนุญาตให้ *ขอ* สิทธิ์เกินกว่าที่ sandbox ให้ไว้เลย ดังนั้นทุก action ที่ถูกบล็อกจะล้มเหลวทันที อาการที่พบบ่อยใน Codex session:

- Codex บอกว่ามีสิทธิ์แค่อ่าน `.git` และไม่สามารถสร้าง branch หรือ commit ได้
- Gradle: `Could not create service of type FileLockContentionHandler … java.net.SocketException: Operation not permitted`
- SwiftPM: `… is not accessible or not writable, disabling user-level cache features` ตามด้วย `unable to open output file '~/.cache/clang/ModuleCache/…'`
- `pyenv: cannot rehash: ~/.pyenv/shims isn't writable`

**ทำไม terminal ของคุณถึงไม่เจอปัญหานี้**

session `codex` แบบ interactive ปกติจะรันด้วย sandbox `workspace-write` เดียวกัน แต่ใช้ `approval_policy=on-request` เมื่อคำสั่งต้องการสิทธิ์มากกว่านั้น (เขียนลง `.git`, ดาวน์โหลด, cache นอก project) Codex จะรันคำสั่งนั้นใหม่พร้อม escalation request ถ้า `~/.codex/config.toml` ของคุณตั้งค่า reviewer อัตโนมัติไว้ เช่น `approvals_reviewer = "guardian_subagent"` reviewer ตัวนั้นจะอนุมัติหรือปฏิเสธ request ให้ และคุณจะไม่เห็น prompt เลย ดังนั้น terminal *ก็* ออกไปนอก sandbox จริงๆ เพียงแต่ทำแบบเงียบๆ ภายใต้ `never` เส้นทางนี้ไม่มีอยู่เลย ส่วน `on-request` ซึ่งเป็นค่าเริ่มต้นจะมีเส้นทางนี้ แต่ต้องตั้งค่า reviewer ไว้เท่านั้น

**การเลือกค่าที่เหมาะสม**

| `CODEX_APPROVAL_POLICY` + `CODEX_SANDBOX_MODE` | prompt ใน Telegram | ออกไปนอก sandbox ได้หรือไม่? |
|---|---|---|
| `never` + `workspace-write` | ไม่มี | ไม่ได้ action ที่ถูกบล็อกจะล้มเหลว |
| `on-request` + `workspace-write` (ค่าเริ่มต้น) | ไม่มี (แอปนี้ไม่ส่งต่อ prompt) | ได้เฉพาะเมื่อ Codex config ของคุณมี `approvals_reviewer` ที่อนุมัติ request นั้น ถ้าไม่มี ก็ไม่มีใครอนุมัติได้ ให้ถือว่าไม่ได้รับอนุมัติ |
| `never` + `danger-full-access` | ไม่มี | ไม่มี sandbox เลย Codex ทำได้ทุกอย่างที่บัญชีผู้ใช้ของคุณทำได้ |

`on-request` (ค่าเริ่มต้น) ให้ Codex เข้าถึงได้ *มากกว่า* `never` ไม่ใช่น้อยกว่า: sandbox เหมือนเดิม แต่มีทางออกจาก sandbox เมื่อ reviewer เห็นด้วย เลือก `never` ถ้าคุณต้องการให้ action ที่ถูกบล็อกล้มเหลวทันทีโดยไม่เคยขอ escalation ใช้ `on-request` ต่อไปถ้าคุณต้องการให้ bot ทำงานเหมือน terminal ของคุณ และคุณใช้ reviewer อัตโนมัติอยู่แล้วที่นั่น เลือก `danger-full-access` เฉพาะกับ project และ prompt ที่คุณไว้ใจเต็มที่เท่านั้น

**ตรวจสอบว่าเกิดอะไรขึ้นใน session**

log ของ Codex session อยู่ที่ `~/.codex/sessions/YYYY/MM/DD/rollout-*-<session-id>.jsonl` ค้นหา `Operation not permitted` หรือ `not writable` ในไฟล์เพื่อหาการปฏิเสธจาก sandbox และค้นหา `require_escalated` เพื่อหา escalation request รายการ `turn_context` จะแสดง `approval_policy` และ sandbox ที่ turn นั้นใช้รันจริง
</details>

<details>
<summary><b>ทำไม <code>claude --resume</code> ใน terminal ปกติถึงไม่แสดง session ที่สร้างจาก Telegram?</b></summary>

นี่คือพฤติกรรมปกติของ Claude Code CLI ไม่ใช่บั๊กของแอปนี้

session ที่สร้างโดย bot นี้จะรันผ่านโหมด headless `-p`/print ของ Claude Code ซึ่ง Claude Code จะติดแท็ก session ที่เริ่มด้วยวิธีนี้ใน transcript ว่า `entrypoint: "sdk-cli"` ต่างจาก `entrypoint: "cli"` ของ session ที่คุณเริ่มโดยพิมพ์ `claude` ตรงๆ ใน terminal ตัวเลือก `claude --resume` แบบ interactive (ไม่ระบุ session ID) จะแสดงเฉพาะ session ที่มี entrypoint เป็น `cli` เท่านั้น — มันซ่อน run ที่มาจาก headless/SDK โดยตั้งใจ เพราะถือว่าเป็น output ของระบบอัตโนมัติ ไม่ใช่บทสนทนาที่ตั้งใจให้กลับมาต่อด้วยมือ

ข้อมูล session เองไม่ได้หายหรือแตกต่างไปแต่อย่างใด มันคือ session ของ Claude Code ปกติที่ resume ได้เต็มรูปแบบ เก็บอยู่ที่ `~/.claude/projects/<encoded-project-path>/<session-id>.jsonl` เมื่อคุณมี ID แล้วก็ resume ได้โดยตรง:

```bash
claude --resume <session-id>
```

นี่คือเหตุผลที่แอปนี้มีระบบค้นหา session ของตัวเอง (ใช้โดย `/switch`) แทนที่จะพึ่ง picker แบบ native — มันสแกนไฟล์ JSONL โดยตรงและจับคู่ด้วย project path ทำให้ session ที่สร้างจาก Telegram ปรากฏที่นั่น แม้จะไม่เคยปรากฏใน `claude --resume` ธรรมดาเลยก็ตาม

Codex และ Copilot ไม่ได้แยกความแตกต่างระหว่าง interactive กับ headless แบบนี้ในคำสั่ง resume/list ของตัวเอง จึงเป็นเหตุผลว่าทำไม session ของ provider เหล่านั้นยังคงแสดงตามปกติใน terminal ทั่วไป
</details>

<details>
<summary><b>แอปนี้กิน token มากกว่าการใช้ terminal ของ Claude Code โดยตรงหรือไม่?</b></summary>

ไม่ใช่เพราะ overhead ต่อการเรียกที่ต่างกันโดยพื้นฐาน — โหมด headless (`-p`) และ Claude Code แบบ interactive ใช้ protocol และโครงสร้างราคาเดียวกัน แต่ในทางปฏิบัติ การใช้งานผ่าน Telegram แบบ 24/7 สามารถกิน token มากกว่าการใช้งานผ่าน terminal ทั่วไปอย่างเห็นได้ชัด ด้วยเหตุผลสองข้อที่ส่งผลซ้อนกัน:

- **session สามารถโตได้ไม่จำกัด** เพราะ bot จะ resume session เดิมต่อไปเรื่อยๆ ข้ามชั่วโมงหรือข้ามวันอย่างสะดวก session หนึ่งจึงสะสม turn เป็นร้อยและ transcript เป็นเมกะไบต์ได้ ถ้าไม่เคย rotate เลย ใน terminal แบบ interactive คุณมักจะทำงานเสร็จแล้วเริ่มใหม่ในครั้งถัดไปโดยธรรมชาติมากกว่า ทำให้ context เล็กกว่า
- **ช่วง idle ระหว่างข้อความ Telegram ทำให้ prompt cache หมดอายุ** prompt cache ของ Claude มี TTL สั้น ถ้าคุณตอบภายใน window นั้น turn ถัดไปจะเป็น cache read ที่ถูก แต่ถ้ามีช่วงห่างนาน (เช่น คุณไปนอนแล้วตอบตอนเช้า) context ที่สะสมไว้ *ทั้งหมด* จะต้องถูกประมวลผลใหม่ตั้งแต่ต้นในข้อความถัดไปในรูปแบบ cache write ที่แพงกว่ามาก — และค่าใช้จ่ายนี้จะยิ่งสูงขึ้นตามขนาดของ session ที่สะสมมา นี่คือเหตุผลที่ usage อาจพุ่งขึ้นทันทีที่คุณส่งข้อความแรกของวัน แม้จะยังไม่ถึงช่วง "peak" ก็ตาม

**วิธีบรรเทา:** รัน `/compact` เป็นระยะกับ session ที่ใช้งานยาวนาน (แอปนี้รองรับเป็นคำสั่ง Telegram) แทนที่จะปล่อยให้ session รันไปเรื่อยๆ ไม่มีที่สิ้นสุด โดยเฉพาะถ้าสังเกตว่ามัน idle มานาน การเริ่ม session ใหม่ด้วย `/new` สำหรับงานที่ไม่เกี่ยวข้องกันก็ช่วยควบคุม context — และค่าใช้จ่าย — ให้อยู่ในขอบเขตได้เช่นกัน

ตอนนี้แอปทำสิ่งนี้ให้โดยอัตโนมัติด้วย โดยผสาน signal สองอย่างต่อ provider เพื่อจะขัดจังหวะคุณเฉพาะตอนที่มีนัยสำคัญจริงๆ: threshold ของช่วง idle (`CLAUDE_LONG_GAP_SECONDS` / `CODEX_LONG_GAP_SECONDS` / `COPILOT_LONG_GAP_SECONDS`) *และ* context ที่ session สะสมไว้แล้วมากแค่ไหน (จะข้ามคำเตือนสำหรับ session เล็กๆ ที่ต้นทุนต่ำ แม้จะ idle มาสักพักแล้วก็ตาม เพราะการประมวลผลใหม่ทั้งหมดแทบไม่มีต้นทุนอยู่แล้ว) ค่าเริ่มต้น: 1 ชั่วโมงทั้งสำหรับ Claude Code และ Codex — ตัวเลขของ Claude มีหลักฐานจริงรองรับ (ดูด้านบน) และแม้ OpenAI จะไม่มีเอกสารระบุไว้สำหรับ Codex แต่ cache ของ Codex เองก็มักจะอยู่ได้สั้นกว่า Claude อยู่แล้ว การตั้งให้เท่ากับ threshold ของ Claude จึงไม่เสียความแม่นยำ แค่ลดจำนวนครั้งที่ขัดจังหวะ (ยิ่งตอนนี้จับคู่กับ size gate ด้วย) ส่วน Copilot ปิดใช้งานโดยค่าเริ่มต้น เพราะ[เอกสารของ GitHub เอง](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management)ระบุว่า Copilot CLI ไม่มี inactivity timeout เลย และ auto-compact context ของตัวเองอยู่แล้วโดยธรรมชาติ (ที่ระดับการใช้งานประมาณ 80-95%) ตรงนี้จึงไม่มีอะไรเกี่ยวกับ idle ที่ต้องเตือน จึงปล่อยให้เป็นหน้าที่ของกลไกของ Copilot เองแทนที่จะสร้างขึ้นมาเอง ตั้งค่า `COPILOT_LONG_GAP_SECONDS` เป็นตัวเลขบวกได้ถ้าต้องการให้มีการแจ้งเตือนแบบ idle สำหรับ Copilot เช่นกัน

เมื่อเข้าเงื่อนไขทั้ง threshold และ size gate แอปจะกันข้อความของคุณไว้ก่อนแล้วถามว่า:

> ⏳ session นี้ idle มาแล้ว {gap} การ resume ตอนนี้มีแนวโน้มจะประมวลผลบทสนทนาทั้งหมดใหม่ตั้งแต่ต้น (cache การตอบกลับของ provider น่าจะหมดอายุแล้ว) ซึ่งอาจกิน token มากกว่าปกติอย่างมาก การ compact ก็ต้องประมวลผล context ปัจจุบันใหม่หนึ่งครั้งเพื่อเขียนสรุปเช่นกัน จึงอาจกิน token มากได้เช่นกันหาก session นี้ใหญ่อยู่แล้ว การสลับไปยัง session ใหม่จะข้ามการประมวลผลใหม่นี้ไปทั้งหมด แต่จะเริ่มต้นโดยไม่มีความจำของบทสนทนานี้เลย ต้องการสลับไปยัง session ใหม่ compact ก่อน หรือดำเนินการต่อเลย?
>
> [🆕 สลับไปยัง session ใหม่]
> [🔄 Compact ก่อน]
> [⚠️ ดำเนินการต่อเลย]

โปรดทราบว่า `/compact` เองก็ไม่ได้ฟรีจากต้นทุนนี้: มันทำงานโดย resume session ปัจจุบัน (ที่อาจเย็นแล้ว) และขอให้มันสรุปตัวเอง จึงยังต้องจ่ายต้นทุนการประมวลผล transcript ทั้งหมดใหม่แบบครั้งเดียวเหมือนกับการตอบกลับตามปกติ — ต่างกันตรงที่คุณจะจ่ายต้นทุนนั้นเพียงครั้งเดียวแทนที่จะจ่ายทุก turn ถัดไป เพราะ session ที่ได้จะเริ่มต้นเล็ก **สลับไปยัง session ใหม่** เป็นตัวเลือกเดียวที่หลีกเลี่ยงการประมวลผลใหม่นี้ได้ทั้งหมด: มันทิ้ง context ของ session เก่าไปโดยไม่เคย resume มันเลย แล้วเริ่มต้นใหม่ทั้งหมด แลกกับการสูญเสีย context นั้นไปทั้งหมดแทนที่จะบีบอัดเป็นสรุป

ถ้าเลือก **สลับไปยัง session ใหม่** จะเริ่ม session ใหม่ที่ว่างเปล่าทั้งหมด แล้วดำเนินการต่อด้วยข้อความของคุณที่นั่น — ตั้งชื่อตาม session เดิมพร้อม suffix `-newN` ที่เพิ่มขึ้นเรื่อยๆ (เช่น `fix-bug` → `fix-bug-new1` → `fix-bug-new2` ถ้าสลับอีกครั้ง) เพื่อให้ยังแยกจาก session ต้นฉบับได้ใน `/switch` ถ้าเลือก **Compact ก่อน** จะสรุป session, เริ่ม session ใหม่จากสรุปนั้น แล้วดำเนินการต่อด้วยข้อความของคุณบน session ใหม่ — ตั้งชื่อคล้ายกันแต่ใช้ suffix `-resumeN` แทน (เช่น `fix-bug` → `fix-bug-resume1` → `fix-bug-resume2` เมื่อ compact ครั้งถัดไป) ถ้าเลือก **ดำเนินการต่อเลย** ก็จะดำเนินการต่อบน session เดิมตามปกติ ปิดการตรวจสอบทั้งหมดนี้ได้ด้วย `LONG_GAP_WARNING_ENABLED=false`
</details>

<details>
<summary><b>เซสชัน Claude ล้มเหลวกะทันหันด้วยข้อความ "Failed to authenticate: OAuth session expired and could not be refreshed"</b></summary>

เรื่องนี้สามารถเกิดขึ้นได้แม้ `claude auth status` จะรายงานว่าคุณล็อกอินอยู่ และแม้จะเพิ่งล็อกอินใหม่ไปหมาด ๆ เซสชัน OAuth แบบโต้ตอบที่ Claude Code ใช้ตามปกติอาจหยุดทำงานเฉพาะสำหรับวิธีที่บอทนี้สร้างเซสชันแบบ headless และแยก subprocess ออกมา โดยไม่ใช่ความผิดของการล็อกอินจริงของคุณ — เคยพบเจอหลังจากที่ Claude Code CLI อัปเดตอัตโนมัติ และอาจเกิดขึ้นเป็นระยะ ๆ ได้เช่นกัน

หากผู้ใช้เจอปัญหานี้แบบสด ๆ ผ่าน `/new`, เซสชันที่กลับมาทำงานต่อ หรือข้อความใด ๆ บอทจะจดจำความล้มเหลวเฉพาะนี้ได้และตอบกลับด้วยคำแนะนำการแก้ไขทันที แทนที่จะเป็น error ดิบจาก CLI

**วิธีแก้ไข** บนโฮสต์ที่รันบอทนี้:

1. รันคำสั่ง `claude setup-token` แล้วอนุมัติการเข้าถึงในเบราว์เซอร์ที่เปิดขึ้น **โทเค็นจริงจะถูกแสดงในเทอร์มินัลหลังจากนั้น (ขึ้นต้นด้วย `sk-ant-oat01-`) ไม่ได้แสดงในเบราว์เซอร์แต่อย่างใด** — การคัดลอกอะไรบางอย่างจากหน้าเบราว์เซอร์แทนที่จะเป็นเทอร์มินัลเป็นความผิดพลาดที่พบบ่อยและจะใช้งานไม่ได้ วิธีนี้จะสร้างโทเค็นยืนยันตัวตนที่มีอายุยาวนาน (ประมาณ 1 ปี) ซึ่งเป็นกลไกที่ Anthropic รองรับอย่างเป็นทางการสำหรับการใช้งานแบบ headless/อัตโนมัติ (เดียวกับที่ใช้กับ GitHub Actions) — ต่างจากเซสชัน OAuth แบบโต้ตอบ มันไม่ต้องพึ่งพาการทำงานของ Keychain/การรีเฟรชเซสชันจากโพรเซสเบื้องหลังที่แยกออกมา ดังนั้นเมื่อตั้งค่าแล้วก็ไม่น่าจะต้องแตะต้องอีกจนกว่าจะหมดอายุ
2. คัดลอกโทเค็นที่แสดง แล้วบันทึกด้วยคำสั่งที่ตรงกับวิธีที่คุณรันแอปนี้ — คำตอบของบอทเองจะเลือกคำสั่งที่ถูกต้องให้อัตโนมัติ แต่ไว้อ้างอิง:
   - ติดตั้งผ่าน `pip` หรือ `install.sh` แบบบรรทัดเดียว (Quick Start วิธีที่ A/B): `coding-agent-telegram claude-auth <token>`
   - รันจาก repository ที่ clone มาด้วย `./startup.sh` (Quick Start วิธีที่ C): `./startup.sh claude-auth <token>`

   คำสั่งทั้งสองจะบันทึกโทเค็นเป็น `CLAUDE_CODE_OAUTH_TOKEN` ในไฟล์ env ของคุณ และตรวจสอบการยืนยันตัวตนของ Claude ใหม่ทันที ทำให้คุณรู้ผลสำเร็จ/ล้มเหลวทันที แทนที่จะรีสตาร์ทแบบมั่ว ๆ แล้วหวังผล
3. รีสตาร์ทบอทเพื่อให้โพรเซสที่กำลังทำงานอยู่รับการเปลี่ยนแปลงนี้ไป

คุณสามารถข้ามคำสั่งแล้วตั้งค่า `CLAUDE_CODE_OAUTH_TOKEN=<token>` ในไฟล์ env (`.env_coding_agent_telegram`) ด้วยตัวเองโดยตรงก็ได้ — คำสั่งสองคำสั่งข้างต้นเป็นเพียงตัวช่วยห่อหุ้มการทำแบบนั้นให้สะดวกขึ้น พร้อมกับการตรวจสอบยืนยันเพิ่มเติม
</details>

## 📌 หมายเหตุ

- โปรเจกต์นี้ออกแบบมาสำหรับผู้ใช้ที่รัน agents แบบ local บนเครื่องของตนเอง
- Telegram bot เป็น control surface ไม่ใช่ execution environment
- หากคุณรันหลาย bot ก็ยังจัดการทั้งหมดได้ด้วย เซิร์ฟเวอร์โพรเซส เดียว
