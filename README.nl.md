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
  <p><strong>Lichtgewicht, multi-bot, multi-sessie, multitasking, 24/7 AI Coding Agent</strong></p>
  <p>Bedien je lokale AI Coding Agent vanaf elke plek via Telegram.</p>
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

   ## ✨ Waarom dit project
  - ✅ Lichtgewicht: geen zware frameworks, volledig transparant
  - ✅ Multi-bot: meerdere chats, meerdere sessies
  - ✅ Gebruik Telegram om Codex / Copilot / Claude Code CLI te bedienen
  - ✅ Antwoorden en gewijzigde bestanden eenvoudig beoordelen in codeblokken
  - ✅ Vervolgvragen kunnen in de wachtrij terwijl de agent werkt
  - ✅ Accepteert ✏️ tekst-, 🌄 afbeelding- en 🎙️ spraakberichten

   ## 🔁 Naadloos wisselen tussen apparaten en sessies

  Start een sessie in Telegram en ga later verder met dezelfde Codex/Copilot/Claude Code CLI-sessie op je computer, zonder gedoe. Met `/switch` kun je ook eenvoudig van Telegram terug naar de command line schakelen.
  
  - Gebruik `/switch` om een lokale sessie voort te zetten
  - Historische sessies worden ook ondersteund

   ## 🛠️ Typische lokale flow
   ```bash
   coding-agent-telegram # of voer ./startup.sh uit
   ```

   ##### In Telegram:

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

→ Installeren met één regel: 
```
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

<table>
   <tr>
   <td width="65%" valign="top">

   ## 🔐 Beveiliging

- Whitelist voor privéchats via `ALLOWED_CHAT_IDS`
- Slechts één actieve agent per project om conflicterende writes te beperken
- Diffs van gevoelige bestanden worden verborgen
- API-sleutels, tokens, `.env`-waarden, certificaten, SSH-sleutels en vergelijkbare geheime uitvoer worden gemaskeerd voordat ze naar Telegram worden gestuurd
- Runtime-appdata blijft onder `~/.coding-agent-telegram`
- Bestaande mappen kunnen een trust-bevestiging vereisen vóór muterende Git-bewerkingen
- De server doet geen verborgen externe calls. Jij houdt de controle.
- Draait Codex standaard binnen zijn sandbox (`workspace-write`), zodat je `danger-full-access` niet hoeft toe te staan. De sandbox blokkeert schrijven naar `.git`, netwerktoegang en schrijven buiten het project; zie de FAQ voor wat dat betekent en hoe je het aanpast
- De Claude Code-integratie ondersteunt configureerbare permission modes en allow/deny-lijsten voor tools
   </td>
   <td width="35%" valign="top">

   ## ✅ Vereisten

Voordat je de server start, zorg dat je hebt:

- Python 3.9 of nieuwer
- Een Telegram bot token van _@BotFather_
- Je Telegram chat ID
- Codex CLI en/of Copilot CLI en/of Claude Code CLI lokaal geïnstalleerd
- [Codex CLI installatie](https://developers.openai.com/codex/cli) / [Copilot CLI installatie](https://github.com/features/copilot/cli) / [Claude Code CLI installatie](https://code.claude.com/docs/en/quickstart)
- [Optioneel] Whisper, ffmpeg
   </td>
   </tr>
</table>

## 🦞 Waarom heb ik dit nodig als ik Openclaw al heb?
Openclaw biedt zeer uitgebreide mogelijkheden en heeft al een geïntegreerde agent-loop genaamd Pi-Agent. Het is behoorlijk compleet en bedoeld voor bredere use cases. Ik ben zelf ook fan van Openclaw en heb er eerder mee gecodeerd. Voor coding is het echter niet altijd de beste keuze, door de ingebouwde grote system prompt en extra context. Claude Code / Codex / Copilot zijn voor coding vaak efficiënter, nauwkeuriger, minder afleidend en directer. Dit project blijft bewust eenvoudig en integreert alleen Codex / Copilot / Claude Code CLI. Je delegeert het werk dus rechtstreeks aan Codex / Copilot / Claude Code.

## 🆚 Waarom heb ik coding-agent-telegram nodig als ik Claude Code + Telegram Plugin al heb?

| Mogelijkheid | Claude Code + officiële Telegram Plugin | coding-agent-telegram (met Claude-ondersteuning) |
|--------------|------------------------------------------|--------------------------------------------------|
| Chatten met AI via Telegram | ✅ | ✅ |
| Lokale code bewerken en opdrachten uitvoeren | ✅ | ✅ |
| Vereist een reeds actieve CLI-sessie | **Ja** | **Nee** (start of hervat sessies automatisch) |
| Ondersteuning voor meerdere AI-providers | ❌ Alleen Claude | ✅ Claude Code, Codex CLI, GitHub Copilot CLI |
| Projectbeheer via Telegram | ❌ | ✅ `/project` |
| Branchbeheer via Telegram | Handmatige Git-opdrachten | ✅ `/branch`-workflow |
| Sessies aanmaken en wisselen | Beperkt tot de actieve Claude-sessie | ✅ `/new`, `/switch`, `/current`, `/compact` |
| Bestaande lokale CLI-sessies hervatten | ❌ | ✅ |
| Sessies naadloos voortzetten tussen apparaten | Beperkt | ✅ |
| Bescherming tegen gelijktijdige wijzigingen in dezelfde workspace | ❌ | ✅ Voorkomt dat meerdere agents tegelijkertijd hetzelfde project wijzigen |
| Taakwachtrij wanneer een agent bezig is | ❌ | ✅ |
| Onafhankelijke bestandssnapshots en diffs | ❌ | ✅ |
| Gestructureerde bestandsdiffs bekijken in Telegram | ❌ | ✅ |
| Filteren van secrets en gevoelige diffs | ❌ | ✅ |
| Ingebouwde Git-workflow (pull / push / commit) | Handmatig | ✅ |
| Ondersteuning voor meerdere bots | Meerdere instanties vereist | ✅ Beheerd door één server |
| Statusbeheer op projectniveau | ❌ | ✅ |
| Provider-onafhankelijke architectuur | ❌ | ✅ |

> **Belangrijkste verschil**
>
> De officiële Claude Code Telegram Plugin verbindt Telegram met **één reeds actieve Claude Code-sessie**.
>
> **coding-agent-telegram** fungeert als een **Telegram control plane** waarmee je projecten, branches, sessies, Git-workflows en meerdere coding agents (Claude Code, Codex CLI en GitHub Copilot CLI) vanuit één enkele interface kunt beheren.

### 🏛️ Architectuur

#### Claude Code + Telegram Plugin

```text
Telegram
    │
    ▼
Claude Code Channel
    │
    ▼
Eén actieve Claude Code-sessie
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
Project • Branch • Sessie • Wachtrij • Git • Diff • Secretfilter
```

## 🚀 Snel starten

### Optie A: Bootstrapscript in één regel
```bash
curl -fsSL https://raw.githubusercontent.com/daocha/coding-agent-telegram/main/install.sh | bash
```

### Optie B: Installeren vanaf PyPI met `pip`
```bash
pip install coding-agent-telegram
coding-agent-telegram
```

De geïnstalleerde opdracht `coding-agent-telegram` bevat dezelfde polling-watchdog als `./startup.sh`: deze start de bot opnieuw na een crash of een verouderde Telegram-heartbeat en gebruikt backoff zolang DNS of netwerk niet beschikbaar is.

### Optie C: Uitvoeren vanuit een gekloonde repository
```bash
git clone https://github.com/daocha/coding-agent-telegram
cd coding-agent-telegram
./startup.sh
```

### 🌐 Botserver starten
##### Bij de eerste start maakt de app het env-bestand aan en vertelt welke velden je moet invullen.
##### Start na het bijwerken van het env-bestand opnieuw:
```bash
# als je optie A of optie B volgt, voer dan uit
coding-agent-telegram

# als je optie C volgt, voer dit dan opnieuw uit
./startup.sh
```

## 🎙️ [Optioneel] Spraak-naar-tekstfunctie: lokale OpenAI-Whisper-vereisten voorbereiden

Hiermee schakel je optionele lokale Whisper-gebaseerde spraak-naar-tekst in voor Telegram-spraaknotities. Audiobestanden zijn beperkt tot maximaal `20 MB`.

```bash
# als je via pip hebt geïnstalleerd
coding-agent-telegram-stt-install

# als je vanuit een gekloonde repository werkt
./install-stt.sh
```

Aanbevolen env-instellingen:

```text
ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true
OPENAI_WHISPER_MODEL=base
OPENAI_WHISPER_TIMEOUT_SECONDS=120
```

Opmerkingen:

- Whisper downloadt het gekozen model automatisch bij het eerste gebruik naar `~/.cache/whisper`.
- Als je `OPENAI_WHISPER_MODEL=turbo` kiest, is de kans groter dat de eerste spraaktranscriptie de time-out raakt terwijl `large-v3-turbo.pt` nog wordt gedownload.
- Nadat een spraakbericht is getranscribeerd, stuurt de bot eerst het herkende transcript terug naar Telegram en daarna pas naar de agent. Dat helpt om herkenningsfouten te controleren.

## 🔑 Telegram-instelling

### Een Bot Token krijgen

1. Open Telegram en start een chat met `@BotFather`.
2. Stuur `/newbot`.
3. Volg de stappen om te kiezen:
   - een weergavenaam
   - een bot-gebruikersnaam die eindigt op `bot`
4. BotFather geeft een HTTP API token terug.
5. Zet dat token in `TELEGRAM_BOT_TOKENS` in `~/.coding-agent-telegram/.env_coding_agent_telegram`. 

### Je Chat ID krijgen

De betrouwbaarste manier is de Telegram `getUpdates` API gebruiken met je eigen bot token.

1. Start een chat met je bot en stuur bijvoorbeeld `/start`.
2. Open deze URL in je browser en vervang `<BOT_TOKEN>`:

```text
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
```

3. Zoek het object `chat` in de JSON-respons.
4. Kopieer de numerieke waarde van het veld `id`.
5. Zet die waarde in `ALLOWED_CHAT_IDS` in `~/.coding-agent-telegram/.env_coding_agent_telegram`.

Opmerkingen:

- Voor privéchats is de chat ID meestal een positief geheel getal.
- Als `getUpdates` een lege respons geeft, stuur de bot nog een bericht en probeer opnieuw.

## 📨 Ondersteunde berichttypen

De bot accepteert momenteel:

- tekstberichten
- foto’s
- spraakberichten en audiobestanden wanneer `ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT=true` is ingesteld en de lokale Whisper-vereisten zijn geïnstalleerd
- Codex- en Claude Code-sessies ondersteunen tekst en afbeeldingen; Copilot-sessies ondersteunen momenteel alleen tekst. Video wordt door geen enkele aanbieder ondersteund

## 🤖 Telegram-commando's

<table>
  <tr>
    <td width="332"><code>/start [session_name]</code></td>
    <td>Een gloednieuwe taak vanaf nul starten. De bot vraagt eerst om een sessienaam (<b>eigen sessienaam gebruiken</b> en die typen, of <b>standaard sessienaam gebruiken</b>), begeleidt je daarna door aanbieder, project en branch en maakt ten slotte de nieuwe sessie aan. De projectknoppen tonen de directe, niet-verborgen submappen van <code>WORKSPACE_ROOT</code>, met paginering. Als je <code>session_name</code> opgeeft, wordt de naamvraag overgeslagen.</td>
  </tr>
  <tr>
    <td width="332"><code>/provider</code></td>
    <td>Kies de aanbieder voor nieuwe sessies. Die keuze wordt per bot en chat bewaard totdat je die wijzigt.</td>
  </tr>
  <tr>
    <td width="332"><code>/model</code></td>
    <td>Kies het model voor de actieve sessie, uit de modellijst van de huidige aanbieder. De keuze wordt op die sessie opgeslagen in <code>state.json</code> en wordt gebruikt telkens wanneer de sessie wordt hervat. Het starten van een nieuwe sessie (<code>/new</code>, <code>/switch</code> naar een nieuwe sessie, of <code>/compact</code>) zet dit altijd terug naar het standaardmodel van de aanbieder.</td>
  </tr>
  <tr>
    <td width="332"><code>/model &lt;model_id&gt;</code></td>
    <td>Stel een specifiek model-ID in dat niet op de samengestelde lijst staat. Als dit nog geen bekende keuze is, test de bot eerst met een wegwerp read-only aanroep naar de CLI of het ID daadwerkelijk wordt geaccepteerd voordat het wordt opgeslagen — wijst de CLI het af, dan wordt de foutmelding teruggestuurd naar de chat en wordt er niets opgeslagen.</td>
  </tr>
  <tr>
    <td width="332"><code>/project &lt;project_folder&gt;</code></td>
    <td>Stel de huidige projectmap in. Bestaat de map niet, dan maakt de app die aan en markeert hem trusted. Bestaat hij al maar is hij nog untrusted, dan vraagt de app expliciet om trust.</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;new_branch&gt;</code></td>
    <td>Bereid een branch voor of wissel ernaar voor het huidige project. Als de branch al bestaat, behandelt de bot die als source candidate. Anders gebruikt hij de standaard-branch van de repository als source candidate.</td>
  </tr>
  <tr>
    <td width="332"><code>/branch &lt;origin_branch&gt; &lt;new_branch&gt;</code></td>
    <td>Bereid een branch voor of wissel ernaar met <code>&lt;origin_branch&gt;</code> als source candidate. Voor beide vormen biedt de bot daarna alleen de source choices aan die echt bestaan: <code>local/&lt;branch&gt;</code> en <code>origin/&lt;branch&gt;</code>. Als er maar één bestaat, zie je alleen die. Als geen van beide bestaat, meldt de bot dat de branch-source ontbreekt.</td>
  </tr>
  <tr>
    <td width="332"><code>/current</code></td>
    <td>Toon de actieve sessie voor de huidige bot en chat.</td>
  </tr>
  <tr>
    <td><code>/status</code></td>
    <td>Toont het quotagebruik per provider: 5-uurs- en wekelijkse gebruikspercentages, met reset-tijden. Veroorzaakt nooit een betaalde API-aanroep: Codex is altijd een gratis lokale query, en Claudes cijfers worden alleen hergebruikt van je meest recente echte Claude-activiteit via de bot, getoond als "laatst waargenomen X geleden" (alleen Pro/Max-accounts die via OAuth zijn ingelogd). De twee vensters worden apart bijgehouden: als er een al voorbij zijn reset-tijd is (of nog nooit is waargenomen), toont het N/A totdat je volgende Claude-beurt het bijwerkt, ook als het andere venster nog verse data heeft. Copilot heeft hiervoor geen ondersteunde API en wordt als niet beschikbaar gerapporteerd.</td>
  </tr>
  <tr>
    <td width="332"><code>/new [session_name]</code></td>
    <td>Maak een nieuwe sessie voor het huidige project. Als je geen naam opgeeft, gebruikt de bot de echte sessie-ID. Als aanbieder, project of branch ontbreekt, begeleidt de bot je door de ontbrekende stap.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch</code></td>
    <td>Toon de nieuwste sessies, nieuwste eerst. De lijst bevat zowel bot-managed sessies als lokale Codex/Copilot/Claude Code CLI-sessies voor het huidige project.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch page &lt;number&gt;</code></td>
    <td>Toon een andere pagina met opgeslagen sessies.</td>
  </tr>
  <tr>
    <td width="332"><code>/switch &lt;session_id&gt;</code></td>
    <td>Schakel naar een specifieke sessie via ID. Kies je een lokale CLI-sessie, dan importeert de bot die en gaat daar verder.</td>
  </tr>
  <tr>
    <td width="332"><code>/compact</code></td>
    <td>Maak vanuit de actieve sessie een nieuwe compacte sessie en schakel daarheen over.</td>
  </tr>
  <tr>
    <td width="332"><code>/commit &lt;git commands&gt;</code></td>
    <td>Voer gevalideerde <code>git commit</code>-gerelateerde commando’s uit binnen het project van de actieve sessie. Alleen beschikbaar als <code>ENABLE_COMMIT_COMMAND=true</code>. Muterende Git-commando’s vereisen een trusted project.</td>
  </tr>
  <tr>
    <td width="332"><code>/diff</code></td>
    <td>Toon gewijzigde bestandsnamen voor het project van de actieve sessie, gescheiden in gevolgde en niet-gevolgde bestanden. Gevolgde bestanden krijgen inline-knoppen om de diff per bestand te openen.</td>
  </tr>
  <tr>
    <td width="332"><code>/pull</code></td>
    <td>Voer na bevestiging een Git pull uit vanaf <code>origin</code> voor de branch van de actieve sessie. De bot ververst ook de standaardbranch wanneer dat van toepassing is.</td>
  </tr>
  <tr>
    <td width="332"><code>/push</code></td>
    <td>Voer een Git push uit naar <code>origin &lt;branch&gt;</code> voor de huidige actieve sessie. De bot vraagt om bevestiging voordat hij pusht.</td>
  </tr>
  <tr>
    <td width="332"><code>/log</code></td>
    <td>Toon de laatste vijf Git-commits voor het project van de actieve sessie.</td>
  </tr>
  <tr>
    <td width="332"><code>/reset</code></td>
    <td>Selecteer de lokale of <code>origin</code>-standaard-/huidige branch en bevestig daarna een <code>git reset --hard</code>. Remote doelen worden eerst gepulld.</td>
  </tr>
  <tr>
    <td width="332"><code>/abort</code></td>
    <td>Breek de huidige agent-run voor het huidige project af. Als er vragen in de wachtrij staan, vraagt de bot of die verder verwerkt moeten worden.</td>
  </tr>
</table>

<h2>⚙️ Omgevingsvariabelen</h2>

<h3>Pad van het hoofd-env-bestand:</h3>

<table>
  <tr>
    <td><code>CODING_AGENT_TELEGRAM_ENV_FILE</code></td>
    <td>Gebruik dit als de app naar een specifiek env-bestand moet wijzen.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/.env_coding_agent_telegram</code></td>
    <td>Standaardlocatie van het env-bestand.</td>
  </tr>
  <tr>
    <td><code>./.env_coding_agent_telegram</code></td>
    <td>Alleen gebruikt als dit lokale bestand al bestaat.</td>
  </tr>
</table>

<h3>Verplicht</h3>

<table>
  <tr>
    <td width="332"><code>WORKSPACE_ROOT</code></td>
    <td>Bovenliggende map die je projectmappen bevat.</td>
  </tr>
  <tr>
    <td width="332"><code>TELEGRAM_BOT_TOKENS</code></td>
    <td>Door komma's gescheiden Telegram bot tokens.</td>
  </tr>
  <tr>
    <td width="332"><code>ALLOWED_CHAT_IDS</code></td>
    <td>Door komma's gescheiden Telegram chat-ID's van privéchats die de bot mogen gebruiken.</td>
  </tr>
</table>

<h3>Veelgebruikte instellingen</h3>

<table>
  <tr>
    <td width="332"><code>APP_LOCALE</code></td>
    <td>UI-locale voor gedeelde botmeldingen en commandobeschrijvingen. Ondersteunde waarden: <code>en</code>, <code>de</code>, <code>fr</code>, <code>ja</code>, <code>ko</code>, <code>nl</code>, <code>th</code>, <code>vi</code>, <code>zh-CN</code>, <code>zh-HK</code>, <code>zh-TW</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>DEFAULT_AGENT_PROVIDER</code></td>
    <td>Standaardaanbieder voor nieuwe sessies: <code>codex</code>, <code>copilot</code> of <code>claude</code>. Standaard: <code>codex</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_BIN</code></td>
    <td>Commando om Codex CLI te starten. De applicatie probeert tijdens het initialiseren van <code>.env_coding_agent_telegram</code> automatisch het lokaal geïnstalleerde Codex-pad te detecteren. U kunt ook <code>which codex</code> gebruiken om het pad weer te geven.</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_BIN</code></td>
    <td>Commando om Copilot CLI te starten. De applicatie probeert tijdens het initialiseren van <code>.env_coding_agent_telegram</code> automatisch het lokaal geïnstalleerde Copilot-pad te detecteren. U kunt ook <code>which copilot</code> gebruiken om het pad weer te geven.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_BIN</code></td>
    <td>Commando om Claude Code CLI te starten. De applicatie probeert tijdens het initialiseren van <code>.env_coding_agent_telegram</code> automatisch het lokaal geïnstalleerde Claude-pad te detecteren. U kunt ook <code>which claude</code> gebruiken om het pad weer te geven.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL</code></td>
    <td>Optionele Codex-modeloverride. Laat leeg om het standaardmodel van Codex CLI te gebruiken. Voorbeeld: <code>gpt-5.4</code> <a href="https://developers.openai.com/codex/models" target="_blank">OpenAI Codex/OpenAI-modellen</a></td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL</code></td>
    <td>Optionele Copilot-modeloverride. Laat leeg om het standaardmodel van Copilot CLI te gebruiken. Voorbeelden: <code>gpt-5.4</code>, <code>claude-sonnet-4.6</code> <a href="https://docs.github.com/en/copilot/reference/ai-models/supported-models" target="_blank">Ondersteunde GitHub Copilot-modellen</a></td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_MODEL</code></td>
    <td>Optionele Claude Code-modeloverride.
    Laat leeg om het standaardmodel van Claude Code CLI te gebruiken.
    Voorbeelden: <code>sonnet</code>, <code>opus</code>, <code>haiku</code>
    <a href="https://code.claude.com/docs/en/model-config" target="_blank">Claude Code-modelconfiguratie</a>
    </td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_MODEL_CHOICES</code></td>
    <td>Door komma's gescheiden modellijst die het <code>/model</code>-commando aanbiedt voor Codex. Indien niet ingesteld, wordt de waarde uit de meegeleverde <code>.env.example</code> gebruikt.</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_MODEL_CHOICES</code></td>
    <td>Door komma's gescheiden modellijst die het <code>/model</code>-commando aanbiedt voor Copilot. Indien niet ingesteld, wordt de waarde uit de meegeleverde <code>.env.example</code> gebruikt.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_MODEL_CHOICES</code></td>
    <td>Door komma's gescheiden modellijst die het <code>/model</code>-commando aanbiedt voor Claude Code. Indien niet ingesteld, wordt de waarde uit de meegeleverde <code>.env.example</code> gebruikt; zonder template wordt <code>sonnet,opus,fable,haiku</code> gebruikt.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_APPROVAL_POLICY</code></td>
    <td>Goedkeuringsbeleid dat bij elke run aan Codex wordt doorgegeven (<code>-c approval_policy=…</code>). Het overschrijft <code>~/.codex/config.toml</code>. Standaard: <code>on-request</code>, waarbij Codex om een escalatie buiten de sandbox vragen, waarover vervolgens de <code>approvals_reviewer</code> in je Codex-config beslist; deze app stuurt goedkeuringsprompts nooit door naar Telegram. Is er geen reviewer ingesteld, dan kan niets het verzoek goedkeuren, zodat geblokkeerde acties alsnog mislukken. <code>never</code> betekent dat Codex nooit <i>vraagt</i> om buiten de sandbox te gaan, zodat alles wat de sandbox blokkeert meteen mislukt. Geen van beide waarden heft <b>enige</b> sandboxbeperking op. Zie <i>"Waarom kan Codex vanuit Telegram geen branch maken…"</i> in de FAQ.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SANDBOX_MODE</code></td>
    <td>Sandboxmodus die bij elke run aan Codex wordt doorgegeven (<code>-c sandbox_mode=…</code>). Deze overschrijft <code>~/.codex/config.toml</code>. Een van <code>read-only</code>, <code>workspace-write</code>, <code>danger-full-access</code>. Standaard: <code>workspace-write</code>: schrijven mag alleen binnen de projectmap en tijdelijke mappen; <code>.git</code> blijft alleen-lezen en netwerktoegang staat uit. Het aanmaken van een nieuwe sessie draait altijd <code>read-only</code>, ongeacht deze instelling.</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_SKIP_GIT_REPO_CHECK</code></td>
    <td>Als dit is ingeschakeld, worden trusted-repo-checks van Codex altijd overgeslagen.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_PERMISSION_MODE</code></td>
    <td>Permission mode die aan Claude Code wordt doorgegeven. Een van <code>default</code>, <code>acceptEdits</code>, <code>plan</code>, <code>auto</code>, <code>dontAsk</code>, <code>bypassPermissions</code>, <code>manual</code>. Standaard: <code>bypassPermissions</code> (volledig autonoom, omdat er geen interactieve terminal is om prompts goed te keuren).</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_ALLOWED_TOOLS</code></td>
    <td>Door komma's gescheiden allowlist van Claude Code-tools, volgens de permission rule syntax van Claude Code. Voorbeeld: <code>Read,Edit,Bash(git *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_DISALLOWED_TOOLS</code></td>
    <td>Door komma's gescheiden denylist van Claude Code-tools. Voorbeeld: <code>Bash(rm *)</code></td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_COMMIT_COMMAND</code></td>
    <td>Schakelt het Telegram-commando <code>/commit</code> in. Standaard: <code>false</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>AGENT_HARD_TIMEOUT_SECONDS</code></td>
    <td>Harde timeout voor één agent-run. Standaard: <code>0</code> (uitgeschakeld).</td>
  </tr>
  <tr>
    <td width="332"><code>LONG_GAP_WARNING_ENABLED</code></td>
    <td>Waarschuwt, voordat een sessie wordt hervat die al een tijdje inactief is <em>en</em> genoeg context heeft opgebouwd om een herverwerking kostbaar te maken, dat de prompt-cache van de provider waarschijnlijk is verlopen — met knoppen om eerst te compacten of toch door te gaan. Standaard: <code>true</code>. Zie de FAQ hieronder.</td>
  </tr>
  <tr>
    <td width="332"><code>CLAUDE_LONG_GAP_SECONDS</code></td>
    <td>Inactiviteitsdrempel in seconden voordat de waarschuwing afgaat voor Claude Code-sessies. Standaard: <code>3600</code> (1 uur, overeenkomend met het uitgebreide prompt-cachevenster van Claude Code).</td>
  </tr>
  <tr>
    <td width="332"><code>CODEX_LONG_GAP_SECONDS</code></td>
    <td>Inactiviteitsdrempel in seconden voordat de waarschuwing afgaat voor Codex-sessies. Standaard: <code>3600</code> (1 uur, gelijk aan Claude; OpenAI documenteert geen op inactiviteit gebaseerd cache-vervalgetal voor Codex, en de eigen cache van Codex is sowieso doorgaans korter dan die van Claude, dus aansluiten bij Claude's drempel kost niets aan nauwkeurigheid — gecombineerd met de omvangdrempel zodat kleine sessies niet vervelend worden).</td>
  </tr>
  <tr>
    <td width="332"><code>COPILOT_LONG_GAP_SECONDS</code></td>
    <td>Inactiviteitsdrempel in seconden voordat de waarschuwing afgaat voor Copilot-sessies. Standaard: <code>0</code> (uitgeschakeld). GitHub's eigen documentatie stelt dat Copilot CLI geen inactiviteitstimeout heeft en zijn eigen context al native compact (rond 80-95% gebruik) — er is hier geen op inactiviteit gebaseerd risico om voor te waarschuwen, dus dit vertrouwt op Copilot's eigen mechanisme in plaats van er zelf een te verzinnen. Stel een positieve waarde in als je toch een op inactiviteit gebaseerde melding voor Copilot wilt.</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_TEXT_FILE_MAX_BYTES</code></td>
    <td>Maximale bestandsgrootte die de bot als tekst leest voor de voor/na-momentopname voor per-run diffs. Standaard: <code>200000</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>MAX_TELEGRAM_MESSAGE_LENGTH</code></td>
    <td>Maximale berichtgrootte voordat de app antwoorden splitst. Standaard: <code>3000</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SENSITIVE_DIFF_FILTER</code></td>
    <td>Verberg diffs voor gevoelige bestanden. Standaard: <code>true</code>.</td>
  </tr>
  <tr>
    <td width="332"><code>ENABLE_SECRET_SCRUB_FILTER</code></td>
    <td>Maskeer tokens, sleutels, <code>.env</code>-waarden, certificaten en vergelijkbare geheime uitvoer voordat die naar Telegram wordt gestuurd. Standaard: <code>true</code> (sterk aanbevolen).</td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_INCLUDE_PATH_GLOBS</code></td>
    <td>Forceer dat overeenkomende paden in diffs worden opgenomen. Voorbeeld: <code>.github/*,.profile.test,.profile.prod</code></td>
  </tr>
  <tr>
    <td width="332"><code>SNAPSHOT_EXCLUDE_PATH_GLOBS</code></td>
    <td>Voeg extra diff-exclusies toe boven op de pakketstandaard. Voorbeeld: <code>.*,personal/*,sensitive*.txt</code> Opmerking: <code>.*</code> matcht verborgen paden, inclusief bestanden in verborgen mappen.</td>
  </tr>
</table>




<h3>Spraak naar tekst</h3>

<table>
  <tr>
    <td width="332"><code>ENABLE_OPENAI_WHISPER_SPEECH_TO_TEXT</code></td>
    <td>Standaard: <code>false</code>. Als dit op <code>true</code> staat, worden spraakberichten en audiobestanden herkend. Het systeem controleert de vereiste binaries of bibliotheken en vraagt de gebruiker om ze te installeren als ze ontbreken.</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_MODEL</code></td>
    <td>Model voor Whisper STT. Standaard: <code>base</code><br />Beschikbare modellen: <code>tiny</code> ongeveer <code>72 MB</code>, <code>base</code> ongeveer <code>139 MB</code>, <code>large-v3-turbo</code> ongeveer <code>1.5 GB</code><br />Modellen worden automatisch gedownload bij je eerste spraakbericht. Aanbevolen: <code>base</code> voor algemeen gebruik. Als je betere nauwkeurigheid en kwaliteit wilt, kun je <code>turbo</code> proberen.</td>
  </tr>
  <tr>
    <td><code>OPENAI_WHISPER_TIMEOUT_SECONDS</code></td>
    <td>Standaard: <code>120</code>. Time-out voor het STT-proces. Meestal is de verwerking snel genoeg. Maar als je <code>turbo</code> kiest, kan het eerste spraakbericht door het downloaden van het model de time-out overschrijden, afhankelijk van je internetsnelheid.</td>
  </tr>
</table>

<h3>Status en logs</h3>

<table>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json</code></td>
    <td>Hoofdbestand voor de sessiestatus.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/state.json.bak</code></td>
    <td>Back-upbestand voor de status.</td>
  </tr>
  <tr>
    <td><code>~/.coding-agent-telegram/logs</code></td>
    <td>Logmap.</td>
  </tr>
</table>

Voorbeeld:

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

## 🧠 Sessiebeheer

Sessies zijn gescoped per:

- Telegram-bot
- Telegram-chat

Daardoor kan hetzelfde Telegram-account meerdere bots gebruiken zonder sessies te vermengen.

Voorbeeld:

- Bot A + jouw chat -> backendwerk
- Bot B + jouw chat -> frontendwerk
- Bot C + jouw chat -> infrawerk

De actieve sessie is ook gekoppeld aan:

- projectmap
- aanbieder
- branch-naam wanneer beschikbaar

<details>
<summary><b>Per sessie wordt opgeslagen:</b></summary>

- sessienaam
- projectmap
- branch-naam
- aanbieder
- tijdstempels
- actieve sessiekeuze voor die bot/chat-scope
</details>

### 🔓 Workspace-vergrendeling voor gelijktijdigheid

Er kan maar één agent-run tegelijk actief zijn per **projectmap**, ongeacht welke chat of welke Telegram-bot die heeft gestart.

- **project is bezig**: er draait al een agent-run in die workspace
- **agent is bezig**: die ene run verwerkt de huidige aanvraag nog

De bot dwingt dit af zodat twee agents niet tegelijk naar dezelfde workspace schrijven. Dat verkleint de kans op conflicterende wijzigingen en datacorruptie.

Komt er een bericht binnen terwijl er al een agent draait op hetzelfde project, dan antwoordt de bot direct:

> ⏳ Er draait al een agent op dit project. Wacht tot die klaar is.

De lock wordt in het geheugen gehouden, niet op schijf. Daardoor wordt hij automatisch vrijgegeven wanneer de agent klaar is, faalt of de server herstart.

### Vragen van Claude

Claude gebruikt gestructureerde `AskUserQuestion`-verzoeken om keuzes in Telegram weer te geven, ook voor meerdere vragen en meervoudige selectie. Selecteer antwoorden en druk op **Antwoorden versturen**, of typ een antwoord of een nieuwe vraag. Getypte tekst wordt direct doorgegeven aan het wachtende Claude-verzoek en komt niet daarachter in de wachtrij. Annuleren sluit de vragen; `/abort` stopt de uitvoering. De knoppen vervallen wanneer het verzoek eindigt of de bot opnieuw start.

Gewone tekst en genummerde lijsten van Claude maken nooit knoppen aan. Codex en Copilot behouden hun bestaande tekstgebaseerde antwoordsnelkoppelingen; die knoppen zijn optioneel en blokkeren geen getypte vervolgvragen.

Dit gebruikt het bidirectionele `stream-json`-besturingsprotocol van de Claude CLI, dat ook door de Agent SDK wordt gebruikt, zonder een SDK-afhankelijkheid toe te voegen of de Python-vereiste te wijzigen. De verbindingshandshake is gecontroleerd met Claude Code 2.1.284. Houd Claude Code up-to-date. De instelling `dontAsk` of het verbieden van `AskUserQuestion` schakelt gestructureerde vragen uit; de bot overschrijft deze machtigingsinstellingen niet.

### 💬 Vragen in de wachtrij

Als er al een agent-run actief is op het huidige project, worden latere tekstberichten niet geweigerd maar in een wachtrij geplaatst.

- de nieuwe vraag wordt toegevoegd aan een queued-questions-bestand op schijf
- de huidige agent blijft werken aan de eerdere aanvraag
- wanneer die run normaal eindigt, start de bot automatisch met de verwerking van de vragen in de wachtrij

Wordt de huidige run afgebroken terwijl er nog vragen wachten, dan gaat de bot niet automatisch verder. Hij vraagt dan of de resterende vragen verder moeten worden verwerkt, gegroepeerd of één voor één.

## ⚠️ Diff (bestandswijzigingen)

_Tijdens elke agent-run maakt de bot ook een lichte voor/na-momentopname van het project, zodat gewijzigde bestanden kunnen worden samengevat en diffs naar Telegram kunnen worden gestuurd. Deze momentopname wordt door de bot-app zelf gemaakt, niet door Codex, Copilot of Claude Code._

**Snapshot-opmerkingen:**

- de app loopt de projectmap door vóór en na de run
- voor normale tekstbestanden heeft de per-run momentopnameverschil voorrang op een git-head-diff
- gebruikelijke afhankelijkheids-, cache- en runtime-mappen worden ook overgeslagen
- binaire bestanden en bestanden groter dan `SNAPSHOT_TEXT_FILE_MAX_BYTES` worden niet als tekst geladen
- bij erg grote projecten kan deze extra scan merkbare I/O- en geheugenbelasting toevoegen
- als de momentopname een bestand niet als tekst kan weergeven, valt de app waar mogelijk terug op `git diff`
- voor grote of niet-tekstbestanden kan de diff alsnog worden weggelaten en vervangen door een kort bericht

De momentopname-uitsluitingsregels staan in pakketresources:

- `src/coding_agent_telegram/resources/momentopname_excluded_dir_names.txt`
- `src/coding_agent_telegram/resources/momentopname_excluded_dir_globs.txt`
- `src/coding_agent_telegram/resources/momentopname_excluded_file_globs.txt`

Je kunt deze standaardwaarden in het env-bestand overschrijven zonder het geïnstalleerde package te wijzigen:

- `SNAPSHOT_INCLUDE_PATH_GLOBS`
  Forceer opname van overeenkomende paden in diffs.
  Voorbeeld: `.github/*,.profile.test,.profile.prod`

- `SNAPSHOT_EXCLUDE_PATH_GLOBS`
  Voeg extra diff-uitsluitingen toe boven op de package-standaarden.
  Voorbeeld: `.*,personal/*,sensitive*.txt`
  Opmerking: `.*` matcht verborgen paden, inclusief bestanden in verborgen mappen.

Als include en exclude allebei matchen, wint include.

## 🌿 Branch-gedrag

De bot behandelt project en branch als één geheel.

- het kiezen van een project kiest niet stilzwijgend een ongerelateerde branch
- als branch-invoer nodig is, vraagt de bot je die te kiezen
- wanneer branch-informatie in sessieberichten wordt getoond, worden project en branch samen weergegeven

Wanneer je een branch maakt of wisselt, begeleidt de bot je expliciet bij de bron:

- <code>local/&lt;branch&gt;</code> betekent de lokale branch als bron gebruiken
- <code>origin/&lt;branch&gt;</code> betekent eerst vanaf de remote branch verversen en daarna wisselen

Als de bot ziet dat de in de sessie opgeslagen branch niet overeenkomt met de huidige repository-branch, gaat hij niet blind verder. Hij vraagt welke branch gebruikt moet worden:

- de opgeslagen sessie-branch behouden
- de huidige repository-branch behouden

Als je voorkeursbron-branch ontbreekt, biedt de bot fallback-bronnen aan op basis van de standaard-branch en de huidige branch in plaats van je achter te laten met een kale Git-fout.

## 🔐 Git-trustgedrag

- bestaande mappen volgen `CODEX_SKIP_GIT_REPO_CHECK`
- mappen die via `/project <name>` worden aangemaakt, worden door deze app als trusted gemarkeerd
- bestaande mappen die via `/project <name>` worden gekozen, blijven untrusted tot je trust bevestigt in Telegram
- nieuw aangemaakte projectmappen kunnen dus direct worden gebruikt
- `/commit` kan volledig worden uitgeschakeld met `ENABLE_COMMIT_COMMAND`
- muterende `/commit`-bewerkingen zijn alleen toegestaan voor trusted projecten

## 🪵 Logboeken

Logs worden **zowel naar stdout als naar een roterend logbestand** geschreven onder:

- `~/.coding-agent-telegram/logs` (rotatie bij 10 MB, 3 back-ups)

> **Opmerking:** als je tegelijk naar de terminal kijkt en het logbestand tailt, verschijnt elk bericht twee keer. Dat is verwacht gedrag. Bekijk het één of het ander, niet beide tegelijk.

<details>
<summary><b>Typisch gelogde gebeurtenissen</b></summary>

- bot-start en polling-start
- projectselectie
- sessiecreatie
- sessiewissel
- rapportage van de actieve sessie
- normale run-uitvoering (inclusief een auditlogregel met een ingekorte prompt)
- sessievervanging na mislukte resume
- waarschuwingen en runtime-fouten
</details>

## 🗂️ Projectstructuur

- `src/coding_agent_telegram/`
  hoofdcode van de applicatie

- `tests/`
  testsuite

- `startup.sh`
  lokaal bootstrap- en start-entrypoint

- `src/coding_agent_telegram/resources/.env.example`
  canonieke omgevingssjabloon gebruikt door zowel repo-start als package-installaties

- `pyproject.toml`
  verpakkings- en dependencyconfiguratie

## 📦 Uitgaveversiebeheer

Pakketversies worden afgeleid van Git-tags.

- TestPyPI/testen: `v2026.3.26.dev1`
- PyPI-prerelease: `v2026.3.26rc1`
- PyPI-stable: `v2026.3.26`

## ❓ FAQ / Probleemoplossing

<details>
<summary><b>Waarom kan Codex vanuit Telegram geen branch maken, niet committen en geen Gradle/SwiftPM draaien, terwijl <code>codex</code> in mijn terminal dat wel kan?</b></summary>

Omdat deze app Codex draait met een vast beleid dat in de praktijk strenger is dan je terminal, ook al is de sandbox zelf hetzelfde.

Bij elke Codex-run geeft deze app `-c approval_policy=$CODEX_APPROVAL_POLICY -c sandbox_mode=$CODEX_SANDBOX_MODE` mee, wat alles in `~/.codex/config.toml` **overschrijft**. De standaardwaarden zijn `on-request` en `workspace-write`.

**Wat `workspace-write` toestaat**

| | Toegestaan? |
|---|---|
| Elk bestand lezen | Ja |
| Schrijven binnen de projectmap, `/tmp`, `$TMPDIR` | Ja |
| Schrijven naar `.git` in het project (branch maken, committen, `git worktree add`) | **Nee**, `.git` is alleen-lezen |
| Schrijven naar `.codex`, `.agents` in het project | Nee |
| Schrijven ergens in je thuismap (bijv. `~/.gradle`, `~/Library/Caches`, `~/.cache`, `~/.pyenv/shims`) | Nee |
| Netwerktoegang, inclusief lokale sockets | Nee |

**Wat `never` betekent**

`never` betekent **niet** "nooit geblokkeerd". Het betekent dat Codex nooit meer mag *vragen* dan de sandbox het geeft. Elke geblokkeerde actie mislukt dus meteen. Typische symptomen in een Codex-sessie:

- Codex zegt dat het alleen leestoegang heeft tot `.git` en geen branch kan maken of committen
- Gradle: `Could not create service of type FileLockContentionHandler … java.net.SocketException: Operation not permitted`
- SwiftPM: `… is not accessible or not writable, disabling user-level cache features`, daarna `unable to open output file '~/.cache/clang/ModuleCache/…'`
- `pyenv: cannot rehash: ~/.pyenv/shims isn't writable`

**Waarom je terminal hier geen last van heeft**

Een interactieve `codex`-sessie draait normaal gesproken met dezelfde `workspace-write`-sandbox, maar met `approval_policy=on-request`. Als een commando meer nodig heeft (een schrijfactie naar `.git`, een download, een cache buiten het project), voert Codex het opnieuw uit met een escalatieverzoek. Als je `~/.codex/config.toml` een automatische reviewer instelt, bijvoorbeeld `approvals_reviewer = "guardian_subagent"`, keurt die reviewer het verzoek goed of af en zie je nooit een prompt. De terminal gaat dus *wel degelijk* buiten de sandbox; hij doet het alleen ongemerkt. Onder `never` bestaat die route niet. Onder de standaard `on-request` bestaat hij wel, maar alleen als er een reviewer is ingesteld.

**Een instelling kiezen**

| `CODEX_APPROVAL_POLICY` + `CODEX_SANDBOX_MODE` | Prompts in Telegram | Kan buiten de sandbox gaan? |
|---|---|---|
| `never` + `workspace-write` | Geen | Nee. Geblokkeerde acties mislukken. |
| `on-request` + `workspace-write` (standaard) | Geen (deze app stuurt geen prompts door) | Alleen als je Codex-config een `approvals_reviewer` heeft die het verzoek goedkeurt. Zonder die reviewer kan niets het goedkeuren, dus beschouw het als niet goedgekeurd. |
| `never` + `danger-full-access` | Geen | Er is geen sandbox. Codex kan alles wat je gebruikersaccount kan. |

`on-request` (standaard) geeft Codex *meer* speelruimte dan `never`, niet minder: dezelfde sandbox, plus een uitweg wanneer de reviewer akkoord gaat. Kies `never` als je wilt dat geblokkeerde acties meteen mislukken zonder ooit om een escalatie te vragen. Houd `on-request` als je wilt dat de bot zich gedraagt als je terminal en je daar al op een automatische reviewer vertrouwt. Kies `danger-full-access` alleen voor projecten en prompts die je volledig vertrouwt.

**Nagaan wat er in een sessie is gebeurd**

Codex-sessielogs staan in `~/.codex/sessions/YYYY/MM/DD/rollout-*-<session-id>.jsonl`. Zoek in het bestand naar `Operation not permitted` of `not writable` om sandboxweigeringen te vinden, en naar `require_escalated` om escalatieverzoeken te vinden. De `turn_context`-items laten zien met welke `approval_policy` en sandbox een beurt daadwerkelijk draaide.
</details>

<details>
<summary><b>Waarom toont <code>claude --resume</code> in een gewone terminal geen sessies die vanuit Telegram zijn gemaakt?</b></summary>

Dit is verwacht gedrag van de Claude Code CLI, geen bug in deze app.

Sessies die door deze bot worden gemaakt, lopen via de headless `-p`/print-modus van Claude Code. Claude Code labelt elke zo gestarte sessie in de transcriptie met `entrypoint: "sdk-cli"`, tegenover `entrypoint: "cli"` voor een sessie die je start door direct `claude` in een terminal te typen. De interactieve `claude --resume`-picker (zonder sessie-ID) toont alleen sessies met `cli`-entrypoint — hij verbergt headless/SDK-gestuurde runs bewust en behandelt ze als automatiseringsoutput in plaats van gesprekken die met de hand hervat moeten worden.

De sessiedata zelf is niet kwijt of anders — het is een heel normale, volledig hervatbare Claude Code-sessie, opgeslagen onder `~/.claude/projects/<encoded-project-path>/<session-id>.jsonl`. Zodra je de ID hebt, kun je hem direct hervatten:

```bash
claude --resume <session-id>
```

Dit is precies waarom deze app zijn eigen sessie-detectie meelevert (gebruikt door `/switch`) in plaats van te vertrouwen op de native picker — hij doorzoekt de JSONL-bestanden rechtstreeks en matcht ze op projectpad, zodat vanuit Telegram gemaakte sessies daar wél verschijnen, ook al komen ze nooit voor in een gewone `claude --resume`.

Codex en Copilot maken dit onderscheid tussen interactief en headless niet in hun eigen resume-/lijstcommando's, waardoor sessies van die providers gewoon blijven verschijnen in een normale terminal.
</details>

<details>
<summary><b>Verbruikt deze app meer tokens dan de Claude Code-terminal rechtstreeks gebruiken?</b></summary>

Niet vanwege een inherent verschil in overhead per aanroep — headless (`-p`) en interactieve Claude Code gebruiken hetzelfde onderliggende protocol en dezelfde prijsstelling. Maar in de praktijk kan 24/7-Telegramgebruik merkbaar meer tokens verbruiken dan typisch terminalgebruik, om twee elkaar versterkende redenen:

- **Sessies kunnen onbeperkt groeien.** Omdat de bot gemakshalve dezelfde sessie uren of dagen lang blijft hervatten, kan een sessie honderden beurten en megabytes aan transcriptie opbouwen als je hem nooit roteert. In een interactieve terminal rond je eerder een taak af en begin je de volgende keer opnieuw, waardoor de context kleiner blijft.
- **Inactieve periodes tussen Telegram-berichten laten de prompt-cache verlopen.** Claude's prompt-cache heeft een korte TTL. Antwoord je binnen dat venster, dan zijn vervolgbeurten goedkope cache-reads. Is er een lange pauze (bijvoorbeeld je slaapt en antwoordt de volgende ochtend), dan moet de *volledige* opgebouwde context bij je volgende bericht helemaal opnieuw worden verwerkt als een veel duurdere cache-write — en die kosten groeien met hoe groot de sessie inmiddels is. Daarom kan het verbruik precies pieken op het moment dat je je eerste bericht van de dag stuurt, zelfs nog vóór de "spits".

**Mitigatie:** draai periodiek `/compact` op langlopende sessies (deze app ondersteunt dit als Telegram-commando) in plaats van een sessie onbeperkt door te laten lopen, zeker als je merkt dat hij lang inactief is geweest. Een nieuwe `/new`-sessie starten voor niet-gerelateerd werk helpt ook om context — en kosten — beperkt te houden.

De app doet dit inmiddels ook automatisch, door per provider twee signalen te combineren zodat je alleen wordt onderbroken als het er echt toe doet: een inactiviteitsdrempel (`CLAUDE_LONG_GAP_SECONDS` / `CODEX_LONG_GAP_SECONDS` / `COPILOT_LONG_GAP_SECONDS`) *en* hoeveel context de sessie al heeft opgebouwd (de waarschuwing wordt overgeslagen voor kleine/goedkope sessies, zelfs als ze een tijdje inactief zijn geweest, omdat die vanaf nul herverwerken toch verwaarloosbaar is). Standaardwaarden: 1 uur voor zowel Claude Code als Codex — Claude's getal is onderbouwd met echt bewijs (zie hierboven), en hoewel OpenAI er geen documenteert voor Codex, is de eigen cache van Codex sowieso doorgaans korter dan die van Claude, dus aansluiten bij Claude's drempel kost niets aan nauwkeurigheid en levert simpelweg minder onderbrekingen op, zeker nu gecombineerd met de omvangdrempel; en standaard uitgeschakeld voor Copilot, omdat [GitHub's eigen documentatie](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management) stelt dat Copilot CLI helemaal geen inactiviteitstimeout heeft en zijn eigen context al native compact (rond 80-95% gebruik) — daar is niets inactiviteitsgerelateerds om voor te waarschuwen, dus dit vertrouwt op Copilot's eigen mechanisme in plaats van er zelf een te verzinnen. Stel `COPILOT_LONG_GAP_SECONDS` in op een positieve waarde als je toch een op inactiviteit gebaseerde melding voor Copilot wilt.

Als zowel de drempel als de omvangdrempel worden gehaald, houdt de app je bericht vast en vraagt:

> ⏳ Deze sessie is {gap} inactief geweest. Hem nu hervatten zal waarschijnlijk het hele gesprek helemaal opnieuw verwerken (de responscache van de provider is vermoedelijk verlopen), wat aanzienlijk meer tokens kan kosten dan normaal. Compacten verwerkt de huidige context ook één keer opnieuw om de samenvatting te schrijven, dus dat kan ook veel tokens kosten als deze sessie al groot is. Overschakelen naar een nieuwe sessie slaat die herverwerking helemaal over, maar begint dan zonder enige herinnering aan dit gesprek. Overschakelen naar een nieuwe sessie, eerst compacten, of toch doorgaan?
>
> [🆕 Overschakelen naar nieuwe sessie]
> [🔄 Eerst compacten]
> [⚠️ Toch doorgaan]

Let op: `/compact` zelf is niet gratis wat deze kosten betreft: het werkt door de huidige (mogelijk koude) sessie te hervatten en te vragen zichzelf samen te vatten, dus het betaalt dezelfde eenmalige volledige herverwerking van de transcriptie als gewoon antwoorden — het enige verschil is dat je die kosten daarna maar één keer betaalt in plaats van bij elke volgende beurt, omdat de resulterende sessie klein begint. **Overschakelen naar nieuwe sessie** is de enige optie die die herverwerking helemaal vermijdt: ze laat de context van de oude sessie volledig los zonder hem ooit te hervatten en begint compleet opnieuw — ten koste van het volledig verliezen van die context in plaats van hem tot een samenvatting te comprimeren.

Kies je **Overschakelen naar nieuwe sessie**, dan start er een gloednieuwe, lege sessie en gaat je bericht daar verder — genoemd naar de oude sessie met een oplopend `-newN`-achtervoegsel (bv. `fix-bug` → `fix-bug-new1` → `fix-bug-new2` als je nog eens overschakelt), zodat je hem in `/switch` nog steeds van het origineel kunt onderscheiden. Kies je **Eerst compacten**, dan wordt de sessie samengevat, wordt er een nieuwe sessie gestart op basis van die samenvatting, en gaat je bericht daarna verder op de nieuwe sessie — vergelijkbaar genoemd, maar met een `-resumeN`-achtervoegsel (bv. `fix-bug` → `fix-bug-resume1` → `fix-bug-resume2` bij de volgende compactie). Kies je **Toch doorgaan**, dan gaat het gewoon verder op de bestaande sessie zoals normaal. Schakel de hele check uit met `LONG_GAP_WARNING_ENABLED=false`.
</details>

<details>
<summary><b>Claude-sessies mislukken plotseling met "Failed to authenticate: OAuth session expired and could not be refreshed"</b></summary>

Dit kan gebeuren zelfs wanneer `claude auth status` meldt dat je bent ingelogd, en zelfs direct nadat je opnieuw hebt ingelogd. De interactieve OAuth-sessie die Claude Code normaal gebruikt, kan specifiek stoppen met werken voor de headless, losgekoppelde subprocess-manier waarop deze bot sessies aanmaakt, zonder dat je eigenlijke login de schuld heeft — dit is waargenomen na een automatische update van de Claude Code CLI, en kan ook intermitterend zijn.

Als een gebruiker dit live tegenkomt via `/new`, een hervatte sessie, of een willekeurig bericht, herkent de bot deze specifieke storing en antwoordt direct met herstelinstructies, in plaats van de ruwe CLI-fout.

**Om dit op te lossen**, op de host waarop de bot draait:

1. Voer `claude setup-token` uit en keur de toegang goed in de geopende browser. **Het echte token wordt daarna in je terminal getoond (het begint met `sk-ant-oat01-`), niet in de browser** — iets kopiëren van de browserpagina zelf in plaats van de terminal is een veelgemaakte fout en werkt niet. Dit maakt een langdurig geldig (ongeveer 1 jaar) authenticatietoken aan — Anthropics eigen ondersteunde mechanisme voor headless/geautomatiseerd gebruik (hetzelfde dat gebruikt wordt voor GitHub Actions). In tegenstelling tot de interactieve OAuth-sessie is het niet afhankelijk van een werkende Keychain-/sessievernieuwing vanuit een losgekoppeld achtergrondproces, dus eenmaal ingesteld hoef je het naar verwachting pas weer aan te raken als het verloopt.
2. Kopieer het getoonde token en sla het op met het commando dat past bij hoe je deze app draait — het eigen antwoord van de bot kiest automatisch het juiste, maar ter referentie:
   - Geïnstalleerd via `pip` of de eenregelige `install.sh` (Quick Start Optie A/B): `coding-agent-telegram claude-auth <token>`
   - Draait vanuit een gekloonde repository met `./startup.sh` (Quick Start Optie C): `./startup.sh claude-auth <token>`

   Beide commando's slaan het token op als `CLAUDE_CODE_OAUTH_TOKEN` in je env-bestand en controleren direct opnieuw de Claude-authenticatie, zodat je meteen een geslaagd/mislukt resultaat krijgt in plaats van blind te herstarten en te hopen.
3. Herstart de bot zodat het draaiende proces de wijziging oppikt.

Je kunt het commando ook overslaan en zelf `CLAUDE_CODE_OAUTH_TOKEN=<token>` rechtstreeks in je env-bestand (`.env_coding_agent_telegram`) instellen — de twee commando's hierboven zijn slechts een handig wrapper daaromheen, plus verificatie.
</details>

## 📌 Opmerkingen

- Dit project is bedoeld voor gebruikers die agents lokaal op hun eigen machine uitvoeren.
- De Telegram-bot is een bedieningslaag, niet de uitvoeringsomgeving zelf.
- Als je meerdere bots draait, kunnen die allemaal door één serverproces worden beheerd.
