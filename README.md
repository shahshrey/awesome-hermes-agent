<div align="center">

# Awesome Hermes Agent

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Release](https://img.shields.io/badge/Hermes_Agent-v1.0.0_Olympus-blue)](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)
[![Official Docs](https://img.shields.io/badge/Docs-hermesagent.com-black)](https://hermesagent.com/docs)
[![Marketplace](https://img.shields.io/badge/Plugins-2%2C900%2B-purple)](https://hermes-agent.nousresearch.com/marketplace)

**A curated guide to [Nous Research's Hermes Agent](https://github.com/NousResearch/hermes-agent) — the open-source, self-improving AI agent with persistent memory, reusable skills, MCP support, and a 20+ platform messaging gateway.**

[Quick Start](#quick-start) · [Official](#official) · [Clients](#clients--interfaces) · [Plugins](#official-plugins) · [Proactive](#proactive--always-on) · [Voice & Calling](#voice--phone-calling) · [Skills](#skills--registries) · [Memory](#memory-providers) · [Configs & Bots](#configuration-profiles--bots) · [Workflows](#productivity--workflows) · [Community & X](#community--x) · [Ideas](#ideas-unpackaged-workflows--feature-wishlist)

</div>

> [!NOTE]
> **Hermes Agent ≠ Hermes LLMs.** Hermes Agent is open-source agent software (`NousResearch/hermes-agent`) that works with any model provider or local endpoint. Hermes 3, 4, and 4.3 are separate open-weight language models from Nous Research ([official facts](https://nousresearch.com/hermes.md)).

> [!WARNING]
> **Verify official domains.** Only `hermesagent.com`, `hermes-agent.nousresearch.com`, `nousresearch.com`, `portal.nousresearch.com`, and `github.com/NousResearch` are run by Nous Research ([official domains](https://hermesagent.com/docs/getting-started/official-domains)). Official Hermes mobile apps are not in app stores yet — treat copycat store apps as unofficial.

---

## Quick Start

Install the CLI (macOS, Linux, WSL2) or Windows PowerShell, then run the one-question setup:

```bash
# macOS / Linux / WSL2
curl -fsSL https://hermesagent.com/install.sh | bash
hermes setup
```

```powershell
# Windows (PowerShell)
iex (irm https://hermesagent.com/install.ps1)
```

- **Desktop App:** [macOS (Apple Silicon) & Windows downloads](https://hermesagent.com/desktop).
- **Pricing:** The agent software is MIT-licensed and free to self-host. Optional [Nous Portal](https://portal.nousresearch.com) subscriptions (`$0` Free / `$20` Plus / `$100` Super / `$200` Ultra) add 200+ models, hosted tools, and a [Hermes Cloud](https://hermesagent.com/cloud) instance.

### Mental Model: Which Layer Do I Need?

| Layer | What it is | Reach for it when… |
| --- | --- | --- |
| **Toolset** | Named bundle of built-in tools (`coding`, `debugging`, `safe`, etc.) | You want to turn capabilities on/off per session or bot (`hermes tools`) |
| **Skill** | On-demand `SKILL.md` playbook (`agentskills.io` standard) | Hermes already has the tools and you want a repeatable procedure with zero code |
| **Plugin** | Reviewed Python or Agent Plugins v1 package (`hermes plugins install`) | You need native Hermes tools, lifecycle hooks, gateway channels, or Desktop UI tabs |
| **MCP Server** | External stdio or HTTP tool server (`mcp_servers` in `config.yaml`) | You want to connect databases, SaaS APIs, or external tools shared with other agents |
| **Profile (Agent)** | Isolated Hermes home (`~/.hermes/profiles/<name>/`) | Domains need separate API keys, models, memory, skills, or messaging bot tokens |

<details>
<summary><strong>CLI &amp; Config Cheat Sheet</strong> (click to expand)</summary>

**Essential Commands**

```bash
hermes                        # Start interactive CLI (or `hermes --tui`)
hermes model                  # Pick provider / model (Nous Portal, OpenRouter, Google Ultra, local, etc.)
hermes tools                  # Interactive toolset picker per platform
hermes doctor --fix           # Health check + automatic repairs
hermes prompt-size            # Inspect system prompt token size (key for local models)
hermes mcp                    # Interactive 3-screen MCP server & tool manager
hermes profile create coder   # Create isolated agent home (also installs `coder` CLI alias)
hermes gateway setup          # Configure Telegram, Discord, Slack, WhatsApp, Signal, etc.
hermes import-agent claude-code  # Migrate skills, MCP, rules & memory (also codex, cursor, openclaw)
hermes cron create "in 30m" "Check deploy status"  # One-shot timer (omit `in` for recurring)
```

**Which Markdown File Does What** ([official map](https://hermesagent.com/docs/user-guide/which-file-does-what))

| File | Location | Owner | Purpose |
| --- | --- | --- | --- |
| `SOUL.md` | `~/.hermes/` (home only, never in repos) | You | Durable identity, tone, and style rules (loaded first) |
| `USER.md` | `~/.hermes/memories/` (default 1,375 chars) | Agent | Your role, preferences, and expectations |
| `MEMORY.md` | `~/.hermes/memories/` (default 2,200 chars) | Agent | Environment facts, conventions, and tool quirks |
| `AGENTS.md` / `.hermes.md` | Project repository | You | Repo commands, architecture, and workflows (first match wins over `CLAUDE.md` / `.cursorrules`) |

> Context and memory files snapshot at session start to protect prompt caching. Run `hermes sessions refresh-prompts` to reload edits in live gateway chats without resetting history.

</details>

---

## Official

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** — Core open-source repository (CLI, TUI, Desktop, gateway, tools, and docs).
- **[Hermes Agent Website](https://hermesagent.com)** — Official homepage, installers, and Desktop downloads.
- **[Documentation](https://hermesagent.com/docs)** & **[llms.txt](https://hermesagent.com/docs/llms.txt)** — Full user guide, developer docs, and machine-readable doc index.
- **[Hermes Marketplace](https://hermes-agent.nousresearch.com/marketplace)** — Human-reviewed catalog of 2,900+ official, verified, and community plugins.
- **[v1.0.0 Olympus Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)** — Redesigned Desktop/Webapp, Cloud auto-discovery, login startup, smart prompt-cache management, and unattended git guards.
- **[Official Plugins](https://github.com/NousResearch/hermes-official-plugins)** — First-party plugins built and maintained by Nous Research.
- **[Hermes Labs Plugins](https://github.com/NousResearch/hermes-labs-plugins)** — Experimental Nous-built plugins open for community adoption.
- **[Example Plugins](https://github.com/NousResearch/hermes-example-plugins)** — Reference templates for building custom plugins.
- **[Self-Evolution](https://github.com/NousResearch/hermes-agent-self-evolution)** — Evolutionary optimization of Hermes skills, prompts, and code using DSPy + GEPA.
- **[Nous Portal](https://portal.nousresearch.com)** & **[Hermes Cloud](https://hermesagent.com/cloud)** — Optional managed model gateway, hosted Tool Gateway, and 24/7 cloud agents.
- **[Hermes Agent Enterprise](https://marketplace.microsoft.com/en-hk/product/wa200013263)** — Official Microsoft Teams, Microsoft Store, and Azure enterprise integration.

---

## Clients & Interfaces

| Client | Platforms | Highlights |
| --- | --- | --- |
| **[Hermes Desktop](https://hermesagent.com/desktop)** | macOS (Apple Silicon), Windows | Official native app & matching Webapp with Agents roster, split views, in-app browser, and Cloud sync |
| **[Hermes WebUI](https://github.com/nesquena/hermes-webui)** | Web, Mobile browser | Popular community web & phone UI for operating Hermes Agent remotely |
| **[Hermes Desktop Companion](https://github.com/fathah/hermes-desktop)** | Desktop | Community companion supporting local, SSH, and remote agents with visual capability management |
| **[Hermes Workspace](https://github.com/outsourc-e/hermes-workspace)** | Web (MIT) | Native web workspace combining chat, terminal, memory, skills, and inspector |
| **[Oh-My-Hermes](https://github.com/rlaope/oh-my-hermes)** | CLI, Desktop | Agentic coding framework, workflow packs, and desktop wrapper for Hermes Agent |
| **[Hermes Conduit](https://github.com/kaishi00/hermes-conduit)** | iOS, iPad, Watch, CarPlay, [Desktop](https://github.com/kaishi00/hermes-conduit-desktop) (MIT) | Purpose-built open-source Hermes client with live voice calls, callbacks, multi-dashboard views, and push plugin ([notifier](https://github.com/kaishi00/hermes-conduit-notifier)); unofficial [Android port](https://github.com/hasid111/conduit-android) |
| **[Conduit (Multi-Backend)](https://github.com/cogwheel0/conduit)** | iOS, Android, Desktop (GPL-3.0) | Native client supporting Hermes Agent alongside Open WebUI, LibreChat, and Ollama endpoints |
| **[ClawPanel](https://github.com/qingchencloud/clawpanel)** | macOS, Windows, Linux | Cross-platform Tauri v2 management panel for Hermes Agent and OpenClaw |
| **[AionUi](https://github.com/iOfficeAI/AionUi)** | Desktop | Open-source 24/7 cowork workspace supporting Hermes Agent and 20+ CLI agents |

---

## Official Plugins

All 28 first-party plugins live in [NousResearch/hermes-official-plugins](https://github.com/NousResearch/hermes-official-plugins) and install at reviewed commit pins.

### Productivity & Integrations

| Plugin | Install Command | What It Does |
| --- | --- | --- |
| **[Agent Importers](https://github.com/NousResearch/hermes-official-plugins/tree/main/agent-importers)** | `hermes plugins install agent-importers` | Preview-first migration from OpenClaw, Claude Code, Codex, Cursor, Grok Bot, and OpenBot |
| **[Advanced Delegation](https://github.com/NousResearch/hermes-official-plugins/tree/main/advanced-delegation)** | `hermes plugins install advanced-delegation` | Route `delegate_task` subagents to named model routes or other Hermes profiles |
| **[Home Assistant](https://github.com/NousResearch/hermes-official-plugins/tree/main/homeassistant)** | `hermes plugins install homeassistant` | Event-bus gateway, 4 smart-home control tools, and cron phone notifications |
| **[Spotify](https://github.com/NousResearch/hermes-official-plugins/tree/main/spotify)** | `hermes plugins install spotify` | 7 Spotify Web API tools (playback, Connect devices, queue, playlists, library) |
| **[Google Meet](https://github.com/NousResearch/hermes-official-plugins/tree/main/google-meet)** | `hermes plugins install google-meet` | Join Meet URLs to scrape live captions and optionally speak via OpenAI Realtime |
| **[Teams Meeting Pipeline](https://github.com/NousResearch/hermes-official-plugins/tree/main/teams-pipeline)** | `hermes plugins install teams-pipeline` | Summarize Microsoft Teams transcripts via Graph and deliver to Teams, Notion, or Linear |
| **[Memory Wiki](https://github.com/NousResearch/hermes-official-plugins/tree/main/memory-wiki)** | `hermes plugins install hermes-memory-wiki` | Read-only Desktop/dashboard tab turning session history into browsable wiki pages |
| **[Hermes Mobile Connector](https://github.com/NousResearch/hermes-official-plugins/tree/main/hermes-mobile-app-connector)** | `hermes plugins install hermes-mobile-app-connector` | Encrypted push replies, approval cards, and 16 paired-phone tools (Calendar, Health, etc.) |
| **[Accent Picker](https://github.com/NousResearch/hermes-official-plugins/tree/main/accent-picker)** | `hermes plugins install accent-picker` | Live OKLCH color wheel for retinting Hermes Desktop themes |

### Messaging Platforms & Model Providers

| Plugin | Install Command | What It Does |
| --- | --- | --- |
| **[Feishu / Lark](https://github.com/NousResearch/hermes-official-plugins/tree/main/feishu)** | `hermes plugins install feishu` | DMs, groups, threads, approval cards, docs, and drive tools via `lark-oapi` (default-installed) |
| **[Weixin](https://github.com/NousResearch/hermes-official-plugins/tree/main/weixin)** | `hermes plugins install weixin` | Personal WeChat gateway via Tencent's iLink Bot API with QR login (default-installed) |
| **[QQ Bot](https://github.com/NousResearch/hermes-official-plugins/tree/main/qqbot)** | `hermes plugins install qqbot` | Official QQ Bot API v2 gateway with voice transcription and cron delivery (default-installed) |
| **[X Chat](https://github.com/NousResearch/hermes-official-plugins/tree/main/xchat)** | `hermes plugins install xchat` | End-to-end encrypted X DMs using X's official Chat XDK (`hermes xchat setup`) |
| **[Google Gemini](https://github.com/NousResearch/hermes-official-plugins/tree/main/google)** | `hermes plugins install google` | Official Google AI Ultra sign-in or Gemini API key for Gemini 4 models (default-installed) |
| **[Claude Subscription DirectSDK](https://github.com/NousResearch/hermes-official-plugins/tree/main/claude-subscription-directsdk)** | `hermes plugins install claude-subscription-directsdk` | Experimental: run Hermes turns on a Claude Pro/Max plan through the local `claude` CLI |

### Sandboxes, Security & Dev

| Plugin | Install Command | What It Does |
| --- | --- | --- |
| **[Bubblewrap](https://github.com/NousResearch/hermes-official-plugins/tree/main/bubblewrap)** | `hermes plugins install bubblewrap` | Per-command Linux `bwrap` sandbox hiding SSH keys, cloud creds, and `~/.hermes` |
| **[Singularity / Apptainer](https://github.com/NousResearch/hermes-official-plugins/tree/main/singularity)** | `hermes plugins install singularity` | Rootless container terminal backend for Linux & HPC clusters without Docker |
| **[Hermes Security](https://github.com/NousResearch/hermes-official-plugins/tree/main/hermes-security)** | `hermes plugins install hermes-security` | Parallel-subagent repository security reviewer exporting Markdown, JSON, CSV, and SARIF |
| **[Snyk](https://github.com/NousResearch/hermes-official-plugins/tree/main/snyk)** | `hermes plugins install snyk` | SAST, dependency, container, IaC, and SBOM scanning via Snyk's MCP server |
| **[Camofox](https://github.com/NousResearch/hermes-official-plugins/tree/main/camofox)** | `hermes plugins install camofox` | 11 browser tools backed by self-hosted anti-detection Firefox (`Camoufox`) |
| **[MCP Serve](https://github.com/NousResearch/hermes-official-plugins/tree/main/mcp-serve)** | `hermes plugins install mcp-serve` | Expose Hermes conversations (and safe tools via `--tools`) as a stdio MCP server |
| **[Langfuse](https://github.com/NousResearch/hermes-official-plugins/tree/main/langfuse)** | `hermes plugins install langfuse` | Trace turns, LLM calls, token costs, tools, and subagents to Langfuse |
| **[REA](https://github.com/NousResearch/hermes-official-plugins/tree/main/rea)** | `hermes plugins install rea` | Reverse-engineer native binaries, .NET, Electron, Android, and firmware (~170 tools) |

### Media & Creative

| Plugin | Install Command | What It Does |
| --- | --- | --- |
| **[Blender](https://github.com/NousResearch/hermes-official-plugins/tree/main/blender)** | `hermes plugins install blender` | Official Blender Lab MCP server + skill for reading and editing live Blender 5.1+ scenes |
| **[TouchDesigner](https://github.com/NousResearch/hermes-official-plugins/tree/main/touchdesigner)** | `hermes plugins install touchdesigner` | Drive live TouchDesigner sessions with 20+ operator, GLSL, and audio-reactive references |
| **[Meshy](https://github.com/NousResearch/hermes-official-plugins/tree/main/meshy)** | `hermes plugins install meshy` | Text/image-to-3D generation, rigging, animation, and 3D-print prep with spend confirmations |
| **[ElevenLabs Music](https://github.com/NousResearch/hermes-official-plugins/tree/main/elevenlabs-music)** | `hermes plugins install elevenlabs-music` | Compose, loop, extend, and split stems with synced lyric cards in Hermes Desktop |
| **[ElevenLabs Sound Effects](https://github.com/NousResearch/hermes-official-plugins/tree/main/elevenlabs-sound-effects)** | `hermes plugins install elevenlabs-sound-effects` | Generate sound effects and seamless loops up to 30 seconds on demand |

---

## Community Plugins & Packs

### Verified Partner Plugins

- **[NVIDIA OpenShell](https://hermes-agent.nousresearch.com/marketplace/openshell)** — CNCF sandbox plugin adding OS-enforced egress firewalls, filesystem controls, and masked credentials per profile.
- **[Obsidian](https://hermes-agent.nousresearch.com/marketplace/obsidian)** — Official zero-code Agent Plugins v1 connector for using a local Obsidian vault as a shared knowledge base.

### Standout Community Plugins

- **[hermes-genui](https://hermes-agent.nousresearch.com/marketplace/hermes-genui)** — Reply with interactive sliders, charts, sortable tables, forms, and a Today dashboard instead of walls of text (`hermes plugins install hermes-genui --enable`).
- **[Sidecar for Chrome](https://hermes-agent.nousresearch.com/marketplace/atlas-sidecar-chrome)** — Bring Hermes into your signed-in Chrome side panel with approval cards, per-profile site grants, and draft-only mail (`hermes plugins install atlas-sidecar-chrome --enable`).
- **[hermes-pulse](https://github.com/notwitcheer/hermes-pulse)** — Local low-RAM social radar watching Reddit, Hacker News, and public GitHub with zero API keys (`hermes plugins install notwitcheer/hermes-pulse --enable`).
- **[42-evey/hermes-plugins](https://github.com/42-evey/hermes-plugins)** — Custom plugins for goal management, inter-agent bridging, model selection, and cost control.
- **[hermes-agent-awesome-plugins](https://github.com/apoapostolov/hermes-agent-awesome-plugins)** — SHA-pinned power-user pack: provider quotas, stalled-tool control, reasoning budgets, memory review, and RSS.
- **[hermes-humalike-plugin](https://github.com/Humalike/hermes-humalike-plugin)** — Human-paced speech and identity plugin via Humalike APIs.
- **[hermes-bot-forge](https://github.com/BkashJEE/hermes-bot-forge)** — Generate complete role-configured Hermes bots from a single prompt.
- **[Cronalytics](https://github.com/8bit64k/cronalytics)** — Dashboard plugin for monitoring cron job runs and analytics.
- **[hermes-x-bookmarks](https://github.com/winchxyz/hermes-x-bookmarks)** — Sync and search X bookmarks from Hermes Agent.
- **[hermes-imagination-studio](https://github.com/Keys-Wasserman/hermes-imagination-studio)** — Bridge giving Hermes Agent full control over Imagination Studio.
- **[hermes-davinci-resolve-plugin](https://github.com/wassermanproductions/hermes-davinci-resolve-plugin)** — Automate DaVinci Resolve editing workflows from Hermes.
- **[Bot Shelf](https://hermes-agent.nousresearch.com/marketplace/bot-shelf)** — Zero-code Agent Plugins v1 MCP connector for discovering bots.
- **[Plugin Hackathon Top 10](https://x.com/NousResearch/status/2123882430620733742)** — Winners from ~1,000 entries: [Foreman](https://github.com/PedValme/foreman), [Housemate](https://github.com/RaYYeR220/housemate), Plan Mode, Seedguard, Ariadne, [Mandate](https://github.com/JoeProAI/mandate), safe-swap, [Promise Keeper](https://github.com/MokiMeow/promise-keeper), Hermes Canvas, and Hermes Gadget SDK.

---

## Proactive & Always-On

Make Hermes initiate work on its own (similar to Grok Bot, OpenAI Dots, and Meta Muse) using built-in loops/webhooks plus community catalog plugins.

**Built-in & Upstream**

- **[Recurring Loops (`/loop`)](https://hermes-agent.nousresearch.com/docs/user-guide/features/heartbeat)** — Replaces `/heartbeat` and `/proactive`; run `/loop 10m <prompt> --later --forever` for a quiet, persistent session heartbeat that keeps firing after closing Desktop.
- **[Signed Webhooks](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/webhooks)** & **[Automation Blueprints](https://hermes-agent.nousresearch.com/docs/guides/automation-blueprints)** — Trigger instant runs from GitHub, Linear, CI/CD, PagerDuty, or Microsoft Graph via `hermes webhook subscribe` (or `deliver_only: true` for `$0` push alerts).
- **[Issue #158538 — Proactivity in Hermes](https://github.com/NousResearch/hermes-agent/issues/158538)** — Upstream roadmap tracking native auto-proposed watch cards and an opt-in nightly inbox pass.

**Proactive Catalog Plugins**

| Plugin | Install Command | What It Adds |
| --- | --- | --- |
| **[HeartBeat 2.0](https://github.com/electricsheephq/heartbeat2)** | `hermes plugins install heartbeat2` | Standing roles (charter + notebook + self-set rhythm), autonomous "own time" turns, `$0` deterministic watchers (files, PIDs, URLs, `gh`/`git`, kanban), quiet hours, and daily cost/turn caps |
| **[Proactive Hermes](https://github.com/jjdmev2/proactive-hermes)** | `hermes plugins install proactive-hermes` | Executive-assistant desk watching mail (IMAP IDLE), calendar, Slack, Linear, and web pages; sends one short numbered brief with approval gates before sending or booking |
| **[Hermes Radar](https://github.com/Naroh091/hermes-proactive-radar)** | `hermes plugins install hermes-proactive-radar` | Tracks mail, calendar, GitHub, and chats as long-lived tasks (trips, purchases, commitments), does background legwork, and messages you first only when a decision is needed |
| **[Proactive Continuity](https://github.com/iknowterry/hermes-proactive-continuity)** | `hermes plugins install proactive-continuity` | Glues built-in Kanban, cron, and approvals so Hermes continues multi-step tasks autonomously and gives idle catch-ups |
| **[hermes-wake](https://github.com/getaskclaw/hermes-wake)** | `hermes plugins install hermes-wake` | Wakes the originating chat/topic when detached background work (`systemd-run`, PID, or file) completes so Hermes reports back automatically |
| **[Wake Me When](https://github.com/kruxarth/wake-me-when)** | `hermes plugins install wake-me-when` | Monitors live YouTube, Twitch, HLS, or RTSP streams with local Whisper + OCR and alerts you with a timestamped video clip when your condition fires |
| **[Hermes Routines](https://github.com/crdesign8/hermes-routines)** | `hermes plugins install hermes-routines` | Plain-language Routines page inside Hermes Desktop over built-in cron (no cron syntax required) |
| **[Mandate](https://github.com/JoeProAI/mandate)** | `hermes plugins install mandate` | Learned least-privilege guardrails for unattended cron and proactive runs — blocks out-of-mandate tool calls after you approve a job's normal behavior |

**Community Patterns & Comparisons**

- **[Proactive AI Agents Compared](https://pinggy.io/blog/proactive_ai_agents_compared)** — Deep dive comparing triggers, hosting, and security across Grok Bot, Dots, Muse, Instinct, OpenClaw, and Hermes Agent.
- **[Closing the Control-Plane Gap](https://www.reddit.com/r/hermesagent/comments/1wumxde/closing_most_gaps_between_hermes_vs_dots_and_grok)** — `r/hermesagent` blueprint for SQLite operational state, normalized event triggers, and token-free heartbeats.
- **[Grok Bot + Local Hermes Hybrid](https://x.com/0xMorlex/status/2126364069066158523)** — Pattern using Grok Bot as a lightweight cloud coordinator that delegates heavy local work to a self-hosted Hermes profile's `/v1` endpoint (see also [@JASONMCNAB](https://x.com/JASONMCNAB/status/2126383399615058181)).

---

## Voice & Phone Calling

Talk to a Hermes profile live by voice or dial it from a phone — from built-in Desktop voice mode to iPhone/CarPlay apps and real phone numbers.

**Live Voice (Desktop, Phone Apps & Room Speakers)**

| Option | Install / Link | How It Works |
| --- | --- | --- |
| **[Built-in Voice Mode](https://hermesagent.com/docs/user-guide/features/voice-mode)** | Included in Desktop / CLI / TUI | Full-duplex `gpt-live-1` mode in Hermes Desktop (delegates real tool work to your active profile) plus client-direct streaming STT/TTS |
| **[Hermes Conduit](https://github.com/kaishi00/hermes-conduit)** | `hermes plugins install kaishi00/hermes-conduit-notifier --enable` + [iOS](https://hermesconduit.app/voice) / [Desktop](https://github.com/kaishi00/hermes-conduit-desktop) | MIT open-source live two-way voice calls (Gemini Live, GPT-Live, Grok Live, or local speech server) on iPhone, Watch, CarPlay, and Desktop — interrupt mid-sentence, run jobs, and get a callback when done |
| **[Twring](https://github.com/saasagelabs/twring)** | `hermes plugins install twring` | Call your Hermes from iPhone/Android or let it ring you back; supports live two-way voice + chat, voice/tap dangerous-command approvals, and cron ring alerts |
| **[/call-me](https://github.com/radres/hermes-plugin-call-me)** | `hermes plugins install call-me` | Rings your iPhone (CallKit / AirPods / CarPlay) or Android full-screen when Hermes calls `callme_call` and holds a multi-turn spoken conversation |
| **[hermes-live-voice](https://github.com/Synero/hermes-live-voice)** | `hermes plugins install hermes-live-voice` | Full-duplex `gpt-live-1` inside Hermes Desktop powered by an existing ChatGPT/Codex subscription via the local Codex app-server |
| **[Housemate](https://github.com/RaYYeR220/housemate)** | `hermes plugins install housemate` | Turns old phones, tablets, or laptops into hands-free wake-word room speakers across your house with spoken approvals and intercom |

**Real Phone Numbers (Inbound & Outbound PSTN)**

| Option | Install / Link | Direction & Setup |
| --- | --- | --- |
| **[Talk To My Agent (TTMA)](https://www.talktomyagent.io/hermes-agent-voice)** | `--agent-profile hermes` | Inbound + outbound real phone line bridged over a local loopback shim to Hermes `/v1/responses`, preserving `SOUL.md` and memory |
| **[AgentLine](https://agentline.cloud/build/hermes)** | Hosted skill (from `$20`/mo) | Managed US/Canada phone number + inbound/outbound voice + SMS with no Twilio or SIP setup |
| **[Hermes Voice Gateway](https://github.com/SRai22/hermes-voice-gateway)** | `hermes plugins install hermes-voice-gateway` | Self-hosted Twilio + ElevenLabs + Pipecat bridge that answers inbound phone calls on a dedicated voice profile |
| **[Hermes Phone](https://github.com/winchxyz/hermes-phone)** | `hermes plugins install hermes-phone` | Outbound Twilio + OpenAI Realtime calls placed for you only after explicit approval, relaying mid-call questions to chat |
| **[Clauver](https://github.com/mustafa-ramax/clauver-voice-hermes)** | Open-source MCP (LiveKit + Twilio) | Outbound phone-calling bridge reusing your Hermes config and free Edge TTS |
| **[Hermes Call Me](https://github.com/fozagtx/hermes-call-me)** | `hermes plugins install hermes-call-me` | Outbound CALL-E phone calls to you for risky approvals or status reports, guarded by a spoken PIN + one-time code |
| **[BotPhone](https://github.com/Griffden/botphone-agent-plugin)** | `hermes plugins install botphone` | Zero-code Agent Plugins v1 MCP connector for a managed US/Canada business phone line |
| **[Dial-a-Hermes](https://github.com/ebohdarlington123-cmyk/dial-a-hermes)** | `hermes plugins install dial-a-hermes` | Talk to Hermes over USSD keypad menus with zero mobile data (Africa's Talking compatible) |

---

## Skills & Registries

Skills live in `~/.hermes/skills/` (or `<repo>/.hermes/skills/` and `<repo>/.agents/skills/`), load on demand to save tokens, and double as `/skill-name` slash commands.

- **[Skills System Docs](https://hermesagent.com/docs/user-guide/features/skills)** — Progressive disclosure, `skill_manage` self-creation, security scanning, and Skills Hub (`skills.sh`, ClawHub, LobeHub, GitHub, direct URLs).
- **[agentskills.io](https://agentskills.io)** — Open `SKILL.md` format specification portable across Hermes, Claude Code, Codex, and Cursor.
- **[Curator](https://hermesagent.com/docs/user-guide/features/curator)** — Background skill hygiene covering usage tracking, staleness detection, and archival.
- **[Bundled Hermes Agent Skill](https://hermes-agent.nousresearch.com/docs/user-guide/skills/bundled/autonomous-ai-agents/autonomous-ai-agents-hermes-agent)** — Built-in self-knowledge skill for configuring, theming, and orchestrating Hermes itself.
- **[Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills)** & **[OpenScience](https://github.com/synthetic-sciences/openscience)** — ~480 scientific research skills (bioinformatics, chemistry, physics, ML) referenced in the official Skills Hub docs.
- **[awesome-hermes-skills](https://github.com/ZeroPointRepo/awesome-hermes-skills)** — Curated catalog of bundled, optional, and community skills.
- **[hermes-skill-atlas](https://github.com/codesstar/hermes-skill-atlas)** — Curated map of open-source Hermes Agent skills.
- **[superpowers-zh](https://github.com/jnMetaCode/superpowers-zh)** — Chinese-localized superpowers skills supporting Hermes Agent and 25 other coding tools.

---

## Memory Providers

Built-in `MEMORY.md` + `USER.md` + `session_search` stay active by default. One external provider can run alongside them (`hermes memory setup`).

| Provider | Hosting | Install | Best For |
| --- | --- | --- | --- |
| **[Built-in Memory](https://hermesagent.com/docs/user-guide/features/memory)** | Local (`$0`) | Included | Compact standing notes + exact-string search via `session_search` (pair with a Markdown/Obsidian folder for deep docs) |
| **[Holographic](https://github.com/itpartypattaya/hermes-plugin-holographic)** | Local (`$0`) | `hermes plugins install holographic` | Local-only SQLite + FTS5 external store with trust scoring and zero API keys |
| **[Honcho](https://github.com/plastic-labs/honcho)** | Cloud / Self-hosted | `hermes plugins install honcho` | Multi-agent workspaces with dialectic user modeling |
| **[Hindsight](https://github.com/vectorize-io/hindsight)** | Cloud / Local | `hermes plugins install hindsight` | Entity-graph memory and synthesis (`hindsight_reflect`) |
| **[Mem0](https://github.com/mem0ai/mem0)** | Cloud / Self-hosted | `hermes plugins install mem0` | Server-side automatic extraction and recall |
| **[OpenViking](https://github.com/volcengine/OpenViking)** | Self-hosted (`$0`) | `hermes plugins install openviking` | Self-hosted external memory backend |
| **[Supermemory](https://github.com/supermemoryai/hermes-supermemory)** | Cloud / Self-hosted | `hermes plugins install supermemory` | Managed or self-hosted cross-session recall |
| **[ByteRover](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/byterover.yaml)** | Local / Cloud (Labs) | `hermes plugins install byterover` | Hermes Labs provider paired with `byterover-cli` (`brv`) |
| **[RetainDB](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/retaindb.yaml)** | Cloud (Labs) | `hermes plugins install retaindb` | Hermes Labs cloud memory backend (10 tools) |

**Cross-Agent Shared Memory Hubs**

- **[GBrain](https://github.com/garrytan/gbrain)** — Garry Tan's cited shared-memory brain with native `gbrain setup hermes` MCP setup.
- **[claude-mem](https://github.com/thedotmack/claude-mem)** — AI-compressed cross-session memory shared across Hermes, Claude Code, Codex, and OpenClaw.
- **[memmy-agent](https://github.com/MemTensor/memmy-agent)** — Local shared memory hub syncing context across multiple AI agents.

---

## Tools, Toolsets & MCP

Hermes ships with ~85 built-in tools organized into toggleable toolsets (`hermes tools` or `/tools`).

- **[Tools & Toolsets Overview](https://hermesagent.com/docs/user-guide/features/tools)** — Architecture of built-in tools, terminal backends, and Nous Tool Gateway.
- **[Built-in Tools Reference](https://hermesagent.com/docs/reference/tools-reference)** — Every built-in file, terminal, browser, desktop-GUI, video, kanban, and research tool.
- **[Toolsets Reference](https://hermesagent.com/docs/reference/toolsets-reference)** — Core, composite (`coding`, `debugging`, `safe`), platform, custom (`custom_toolsets`), and dynamic MCP toolsets.
- **[MCP Integration](https://hermesagent.com/docs/user-guide/features/mcp)** — Declare stdio/HTTP servers under `mcp_servers`, filter exposed tools, authenticate with OAuth, and manage live with `/mcp`.
- **[Event Hooks](https://hermesagent.com/docs/user-guide/features/hooks)** — Four hook layers: gateway hooks, plugin hooks, Claude/Cursor-compatible shell hooks (exit code 2 blocks), and signed outbound webhooks.
- **[Computer Use](https://hermesagent.com/docs/user-guide/features/computer-use)** — Background desktop control via `cua-driver` without stealing cursor or focus.
- **[Code Execution](https://hermesagent.com/docs/user-guide/features/code-execution)** — Python RPC (`execute_code`) collapsing multi-step tool pipelines into a single turn.
- **[Nous Tool Gateway](https://hermesagent.com/docs/user-guide/features/tool-gateway)** — Web search, image generation, TTS, and cloud browsers through one Nous Portal login.
- **[CodeGraph](https://github.com/colbymchenry/codegraph)** — Local pre-indexed code knowledge graph reducing tokens and tool calls for Hermes Agent.

---

## Configuration, Profiles & Bots

- **[Configuration Reference](https://hermesagent.com/docs/user-guide/configuration)** — `~/.hermes/` layout, `config.yaml` precedence, `.env` secret expansion, compression, and TTS.
- **[Agents & Profiles](https://hermesagent.com/docs/user-guide/profiles)** — Run isolated homes (`hermes profile create`), CLI aliases, Bot Mode rosters, and cloning rules.
  > **Rule of thumb:** Never point two processes at the same home, and give each messaging profile its own bot token.
- **[Personality & SOUL.md](https://hermesagent.com/docs/user-guide/features/personality)** — Durable identity in `SOUL.md` vs. session-only `/personality` overlays.
- **[Configuring Models](https://hermesagent.com/docs/user-guide/configuring-models)** & **[Fallback Providers](https://hermesagent.com/docs/user-guide/features/fallback-providers)** — Primary/auxiliary model routing, credential pools, and automatic failover (`hermes fallback`).
- **[Messaging Gateway](https://hermesagent.com/docs/user-guide/messaging)** & **[Multiplexing Internals](https://hermes-agent.nousresearch.com/docs/developer-guide/multiplexing-gateway)** — Serve 20+ platforms and multiple profiles from one gateway process with strict secret separation.
- **[Import from Other Agents](https://hermesagent.com/docs/user-guide/import-from-other-agents)** — Preview-first migration from OpenClaw, Claude Code, Codex CLI, and Cursor without leaking credentials.
- **[Security Model](https://hermesagent.com/docs/user-guide/security)** — Eight-layer defense: allowlists, DM pairing, smart approvals, unattended git guards, and context-file scanning.
- **[Credential Vault](https://hermesagent.com/docs/user-guide/features/credential-vault)** — Local encrypted autofill, Bitwarden & 1Password CLI integration, and model-blind one-time codes.
- **[Execution on This Computer](https://hermes-agent.nousresearch.com/docs/user-guide/features/execution-on-this-computer)** — Opt-in bridge letting a remote or Cloud agent run approved local actions on your Desktop machine.

---

## Sandboxes & Deployment

- **[Installation Guide](https://hermesagent.com/docs/getting-started/installation)** — POSIX/Windows installers, Desktop requirements, and `--channel main` / `--skip-browser` flags.
- **[Docker Guide](https://hermesagent.com/docs/user-guide/docker)** — Run Hermes in Docker or use hardened containers (`--cap-drop ALL`, `--pids-limit 256`) as a terminal backend.
- **[Sprites Backend](https://github.com/NousResearch/hermes-plugin-sprites)** — Fly.io Sprites serverless sandbox backend plugin.
- **[Nix Setup](https://hermesagent.com/docs/getting-started/nix-setup)** — Best-effort Tier 2 Nix and NixOS module support.
- **[Android Termux Guide](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/getting-started/termux.md)** — Signed aarch64 APT setup (canary channel).
- **[Linux VPS Guide](https://www.ouiheberg.com/en/documentation/article/install-hermes-agent-on-a-linux-vps)** — Non-root VPS deployment with `systemd` lingering and Telegram/Discord allowlists.
- **[Guest Bot Hardening](https://x.com/j3ffyang/status/2120418068358979662)** — Community checklist for safely exposing a Hermes bot to guests.

---

## Productivity & Workflows

- **[Cron Jobs](https://hermesagent.com/docs/user-guide/features/cron)** — Natural-language schedules, one-shot `in 30m` timers, script-only jobs, and cross-platform delivery.
- **[Zero-Token Background Checks](https://x.com/witcheer/status/2129901241199132801)** — Four built-in layers (`--no-agent --script`, `{"wakeAgent": false}` pre-run gates, `hermes send`, and `cron.model`) so unchanged checks cost `$0`.
- **[Delegation](https://hermesagent.com/docs/user-guide/features/delegation)** — Parallel child subagents (`delegate_task`) with crash auto-resume and per-subagent Git worktrees.
- **[Kanban Multi-Agent](https://hermesagent.com/docs/user-guide/features/kanban)** — Durable SQLite task board for coordinating multiple specialized profiles.
- **[Persistent Goals](https://hermesagent.com/docs/user-guide/features/goals)** — Standing `/goal` loops with `/goal gate add` shell verification checks.
- **[Git Worktrees](https://hermesagent.com/docs/user-guide/git-worktrees)** — Run concurrent Hermes sessions on one repo without checkout conflicts.
- **[Single vs. Multi-Profile Rules](https://x.com/witcheer/status/2129991830377021673)** — Start with one profile + skills; split only when credentials, models, or privacy diverge.
- **[Local Model Tuning Tips](https://x.com/AtlasOmnia/status/2121989992033726528)** — Prune unused bundled skills, disable curator consolidation, check `hermes prompt-size`, and trim toolsets.
- **[Tips & Best Practices](https://hermes-agent.nousresearch.com/docs/guides/tips)** & **[User Stories](https://hermesagent.com/docs/user-stories)** — Official quick wins and real-world founder/developer setups.

---

## Guides, Books & Directories

- **[Official Learning Path](https://hermesagent.com/docs/getting-started/learning-path)** — Structured beginner (1h), intermediate (2–3h), and advanced (4–6h) track.
- **[Official Comparison Hub](https://hermes-agent.nousresearch.com/compare)** — Nous Research comparison vs. OpenClaw, Claude Code, Codex, and OpenCode.
- **[Build a Hermes Plugin](https://hermesagent.com/docs/developer-guide/plugins)** & **[Architecture](https://hermesagent.com/docs/developer-guide/architecture)** — Developer guides for Python plugins, Agent Plugins v1, and `AIAgent` internals.
- **[Hermes Atlas](https://hermesatlas.com)** & **[Masterclass](https://hermesatlas.com/masterclass)** — Community directory of 320+ Hermes tools plus a 10-module video course.
- **[HermesWatcher](https://hermeswatcher.com/start)** — Community first-hour tutorial and topic FAQ index.
- **[The Orange Book](https://github.com/alchaincyf/hermes-agent-orange-book)** — Comprehensive Chinese and English community field guide.
- **[0xNyk/awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent)** — Large independent directory of Hermes skills, plugins, surfaces, and blueprints.
- **[Anil-matcha/awesome-hermes-agent](https://github.com/Anil-matcha/awesome-hermes-agent)** & **[frankxai/awesome-hermes-agents](https://github.com/frankxai/awesome-hermes-agents)** — Community-curated Hermes indexes.
- **[AI Coding Agents Comparison 2026](https://techsona.dev/blog/ai-coding-agents-comparison-2026)** — Independent positioning against Cursor, Codex, Claude Code, and OpenClaw.
- **[Hermes + MCP Tutorial](https://hermes-tutorials.dev/blog/2026-11-21-hermes-agent-mcp-custom-servers-and-skills)** — Pairing custom MCP servers with `SKILL.md` conventions.
- **[9 Best Hermes Plugins](https://www.firecrawl.dev/blog/best-hermes-plugins)** — Starter roundup highlighting Firecrawl, Composio, Langfuse, and memory backends.

---

## Community & X

| Space / Account | Role | Why Follow |
| --- | --- | --- |
| **[Nous Research Discord](https://discord.gg/nousresearch)** | Official server | ~150k members; sneak peeks, troubleshooting, and plugin feedback |
| **[r/hermesagent](https://www.reddit.com/r/hermesagent)** | Subreddit | Real setups, local-model benchmarks, cost reports, and community plugins |
| **[@NousResearch](https://x.com/NousResearch)** | Official X | Releases, verified partner plugins, and hackathon announcements |
| **[@Teknium](https://x.com/Teknium)** | Hermes Agent lead | Product direction, config recipes (e.g., `auxiliary.background_review.enabled`), and model drops |
| **[@witcheer](https://x.com/witcheer)** | Nous community lead | Weekly Almanac digest, local-model tool-call benchmarks, and setup playbooks |
| **[@BearHuddleston](https://x.com/BearHuddleston)** | Core contributor | v1.0 feedback threads and Hermes Cloud transfer updates |
| **[@rlaope](https://x.com/rlaope)** | Builder & judge | Creator of Oh-My-Hermes and Plugin Hackathon judge |
| **[@AtlasOmnia](https://x.com/AtlasOmnia)** | Reddit mod & builder | Sidecar tools, Reddit digests, and practical Docker/venv/cost tips |
| **[@HermesWatcher](https://x.com/HermesWatcher)** | Curator & judge | Community watcher FAQ maintainer and Plugin Hackathon judge |

---

## Ecosystem Integrations

- **[Ruflo](https://github.com/ruvnet/ruflo)** — Multi-player agent swarm harness with adaptive memory and native Hermes, Claude Code, and Codex support.
- **[LangBot](https://github.com/langbot-app/LangBot)** — Multi-platform IM bot orchestrator integrating Hermes Agent, OpenClaw, Dify, and n8n.

---

## Ideas: Unpackaged Workflows & Feature Wishlist

Many of the best Hermes Agent patterns shared on `r/hermesagent` and [@witcheer](https://x.com/witcheer)'s threads are DIY setups or unbuilt ideas — not open-source repos. Use these as inspiration to wire your own skills, cron jobs, or plugins.

### DIY Workflow Ideas (No Repo Required)

**Personal & Life Admin**

- **Medical bill & insurance auditor** — Compare medical bills against insurance portals to flag overpayments and catch past-due premiums before coverage lapses ([community roundup](https://x.com/witcheer/status/2128889315950547322)).
- **Refundable hotel price-drop rebooker** — Check booked refundable stays daily and automatically cancel/rebook whenever the rate drops ([community roundup](https://x.com/witcheer/status/2128889315950547322)).
- **Multi-week document chaser** — Track slow external threads (e.g., buying a house abroad or estate agents), remember who replied, and follow up automatically on days 4, 10, and 21 ([community roundup](https://x.com/witcheer/status/2128889315950547322)).
- **Alarm-triggered voice morning brief** — Pair Home Assistant's phone-alarm sensor + n8n + Hermes so 5 minutes after your alarm rings, your bedroom speaker reads the weather, outfit advice, and overnight research ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1wqhkrg/anyone_with_n8n_with_hermes)).
- **SIP phone call reminders** — Trigger an actual mobile phone call via a SIP client for critical habits like daily medication ([community roundup](https://x.com/witcheer/status/2128889315950547322)).
- **Personal daily newspaper** — Have Hermes compile your overnight cron outputs, research, and links into a morning digest (or host an archive page on your homelab and send only headlines to Telegram) ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1xpa3ft/what_have_you_done_with_hermes_agent_this_week)).

**Voice, Capture & Knowledge**

- **Universal "idea drop" inbox** — Drop a voice note, journal entry, Instagram Reel, or YouTube link into chat and let Hermes classify it, extract notes, and route it to the right folder ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1vm4tuh/hermes_battle_station_wednesday_show_us_what/)).
- **One-button voice capture to Obsidian** — Wire an iPhone Action Button shortcut or an ESP32 voice recorder directly into Hermes to transcribe, structure, and file into Obsidian ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1uqu4nq/esp32_voice_recorder_hermes_obsidian)).
- **Recovery-first homelab runbooks** — Instead of vague summaries, instruct Hermes to log every infra change in Obsidian with *symptom, exact command/file, validation result, and rollback step* ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1vvg6ul/ive_setup_hermes_and_obsidian_im_looking_for)).
- **Staged Obsidian inbox with Git-diff review** — Let Hermes write only into an `_inbox/` folder inside your vault, run a frontmatter check, and review the Git diff before merging into permanent notes ([source](https://x.com/witcheer/status/2127455367021973700)).
- **Read-later backlog triage** — Connect Hermes to Linkwarden or saved bookmarks to periodically summarize, tag, and clear links you never got back to ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1v81f9w/hit_me_with_your_usecases_for_hermes_agent_i_want/)).

**Homelab, Hardware & Ops**

- **"Hermes watches Hermes" morning diff** — Daily cron job checking upstream Hermes commits against your local install and texting a Telegram summary of breaking changes ([r/hermesagent](https://old.reddit.com/r/hermesagent/comments/1tev750/cron_kanban_workflows_how_i_use_hermes_agent_now)).
- **Telegram Supergroup → Proxmox LXC → Mac SSH → Xcode** — Use Telegram forum topics per project to drive a homelab Hermes instance that SSHes into a Mac to run Codex/Xcode builds and ship results back to Telegram ([r/hermesagent](https://www.reddit.com/r/hermesagent/s/deuIrX2bBw)).
- **Automated homelab resource tuning** — Have Hermes audit home servers and VPSes for DB configs, log rotation, unused Docker images, memory leaks, and CPU vs. iGPU offload (e.g., Frigate), then apply only the items you approve ([source](https://x.com/witcheer/status/2125325834529685541)).
- **Old tablet as a Telegram-driven kitchen / ops display** — Repurpose a 2013 iPad polling a tiny local Python server controlled by Hermes over Telegram ("86 the catfish", "start a 4m wings timer") ([source](https://x.com/witcheer/status/2125612221979869485)).
- **Free-model liveness monitor** — Morning cron fetching available free-tier models, pinging each API endpoint to verify it's actually live, and updating your fallback list ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1tfrilq/genuinely_blown_away/)).
- **E-ink dashboard** — Push Hermes morning briefs and home metrics to a repurposed Kindle e-ink display ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1v34auv/what_are_you_use_cases_for_hermes_agent/)).

**Solo Founder & Small Business**

- **24/7 startup ops on an old Linux box** — Run Hermes on spare hardware over Telegram (`/bg` for fire-and-forget jobs): open stacked PRs with a second-model reviewer while keeping final merge human-only, draft emails (send blocked), flag contract red lines, and ping you to VNC in for logins/captchas ([source](https://x.com/witcheer/status/2127726907651461221)).
- **Snap-a-photo resale pipeline** — Send a photo of an item to Hermes to identify it, research fair market value, and draft an eBay listing ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1vhfko2/what_hermesagent_setups_and_workflows_are_you)).
- **Voice notes → field ops paperwork** — Turn spoken job-site notes (e.g., landscaping or trades) into structured job reports, material quantities, client emails, and next-day crew load lists ([community roundup](https://x.com/witcheer/status/2128889315950547322)).
- **Local-first redaction before cloud reasoning** — Use a local model to de-identify sensitive medical or legal records on-device before handing the sanitized text to a frontier model for full report writing ([community roundup](https://x.com/witcheer/status/2128889315950547322)).
- **Show-once browser workflow recorder** — Demonstrate a repetitive browser task once and ask Hermes to codify it into a repeatable `SKILL.md` workflow ([r/hermesagent](https://www.reddit.com/r/hermesagent/comments/1xmutjy/how_i_use_my_hermes_agent_day_to_day_feel_free_to/)).

**Long-Lived Agent Hygiene Patterns**

- **Prevent skill drift on mature installs** — Pin core skills under `skills.auto_load`, turn on `/skills approval on` and `/memory approval on` for diff review, and use `hermes curator lock <skill>`, `pin`, and `rollback` so one-off fixes never corrupt working procedures ([source](https://x.com/witcheer/status/2127455367021973700)).
- **Keep Cron, Kanban, and Workflows separate** — Use **Cron** for time/repetition, **Kanban** for work that spans sessions/specialists (one lead profile delegating only when needed), and **Workflows** for launching a fresh session with a saved prompt + skill bundle ([r/hermesagent](https://old.reddit.com/r/hermesagent/comments/1tev750/cron_kanban_workflows_how_i_use_hermes_agent_now), [multi-agent thread](https://www.reddit.com/r/hermesagent/comments/1w0xh2p/hermes_profiles_kanban_whats_the_intended)).
- **Trust-zone separation** — Either give Hermes full terminal access on a dedicated VM/mini-PC with nothing personal on it, isolate it in Docker on a daily driver, or split profiles by trust zone with custom `approvals.smart_policy` rules ([source](https://x.com/witcheer/status/2126714988291342458)).

### Product & Plugin Wishlist

Recurring friction and unbuilt feature ideas surfaced in [@witcheer](https://x.com/witcheer)'s support threads and `r/hermesagent` — great candidates for upstream PRs or new plugins:

- **Stale prompt-snapshot warnings** — Notify open chats when `SOUL.md`, `MEMORY.md`, or `AGENTS.md` changes mid-session (or if `SOUL.md` is placed inside a repo) and offer a one-click `hermes sessions refresh-prompts` ([source](https://x.com/witcheer/status/2130746809186394280)).
- **Exact-string memory preservation & setup wizard** — Keep PR numbers and commit hashes intact alongside summaries, and turn `hermes memory setup` into a 3-question wizard recommending built-in, Holographic, or Honcho ([memory guide](https://x.com/witcheer/status/2129584146049913306), [bake-off](https://x.com/witcheer/status/2130308668151181646)).
- **True isolation presets for private profiles** — Offer a container or sandbox boundary directly during `hermes profile create` since `--no-credentials` still shares the OS user and default-profile session visibility ([source](https://x.com/witcheer/status/2129991830377021673)).
- **Guided capability picker** — Auto-route newcomers between a skill, Marketplace plugin, or MCP server based on what they're trying to add ([source](https://x.com/witcheer/status/2130354222541701222)).
- **Zero-token cron defaults & explicit cadence prompts** — Propose `--script` / `{"wakeAgent": false}` gates for monitor jobs and ask once-vs-recurring explicitly instead of relying on the word `in` ([token burn](https://x.com/witcheer/status/2129901241199132801), [one-shot timers](https://x.com/witcheer/status/2129757792026100068)).
- **Pre-staged source CLI updates** — Bring Desktop's 10–20s background pre-staging to source CLI installs ([source](https://x.com/witcheer/status/2130625757609066877)).
- **Local-model tool-call probe & auto-LSP prompt** — Add a quick tool-calling sanity probe to `hermes doctor` for quantized local models, and offer `hermes lsp install` on the first coding session in a repo ([quant tests](https://x.com/witcheer/status/2130044679970566182), [LSP](https://x.com/witcheer/status/2130484576782864876)).
- **Native rich UI cards & signed-in browser safety** — Fold core patterns from `hermes-genui` (interactive JSON blocks) and `Sidecar for Chrome` (per-site grants, approval cards, draft-only mail) into the base app ([genui](https://x.com/witcheer/status/2129629443370938538), [Sidecar](https://x.com/witcheer/status/2129946532577497121)).
- **Auto-surface dormant features & diagnostics** — Prompt to enable Kanban when asked for a board, offer `hermes doctor` / `hermes debug share --nous` on failures, and add QR-based mobile pairing ([kanban](https://x.com/witcheer/status/2129867950807019576), [doctor](https://x.com/witcheer/status/2130844953513431102), [AGY request](https://x.com/witcheer/status/2130797516719640832)).
- **First-party local community radar** — Ship or feature a local zero-key launch monitor modeled on `hermes-pulse` ([source](https://x.com/witcheer/status/2127772206251823575)).

---

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
