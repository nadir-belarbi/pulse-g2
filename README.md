# PulseG2

Two-way Telegram action layer and default-NO safety-gated 16kHz voice HUD for Even Realities G2 smart glasses (`@evenrealities/even_hub_sdk` v0.0.16).

## What It Solves

Voice commands on smart-glasses HUDs risk triggering accidental outbound messages or unwanted actions. PulseG2 puts a **default-NO confirmation gate** between incoming Telegram messages / 16kHz voice captures and any executed reply, showing both the translated outbound reply and an on-lens English `MEANING:` back-translation before the wearer taps to send.

## Live Demo & Proof

- **Interactive Static Demo (Zero-Key, Simulated Data):** [nadir-belarbi.github.io/pulse-g2](https://nadir-belarbi.github.io/pulse-g2/)
- **2:32 Demo Video (incl. live cancel proof @ 1:24):** [youtu.be/eCfJjNiswp0](https://youtu.be/eCfJjNiswp0)
- **Release Package (`pulse-g2.ehpk`, 69,056 bytes / 67.4 KB):** [v2.0.0 Release](https://github.com/nadir-belarbi/pulse-g2/releases/tag/v2.0.0)
- **Origin:** Built for *Heads Up: Even Realities Hackathon* (Track 01: Messaging & News)

| 1. Priority Alert + AI Action Chip | 2. Default-NO Safety Gate (`4s=CANCEL`) |
| :---: | :---: |
| ![PulseG2 Priority Inbox on 576x288 G2 Lens](docs/hud-inbox.png) | ![PulseG2 Default-NO Safety Gate on G2 Lens](docs/hud-safety-gate.png) |

| 3. Confirmed Action (Replied + Auto-Pinned Cue) | 4. Companion WebView & Live Telemetry |
| :---: | :---: |
| ![PulseG2 Executed Action Confirmation](docs/hud-executed.png) | ![PulseG2 Companion WebView](docs/companion-ui.png) |

## Architecture & Tech Stack

```mermaid
flowchart LR
  TG["Telegram Bot API
(Opt-In Priority Lane
+ Owner /brief /cue /shield /vip)"] <--> API["Self-Hosted Node Relay (:8787)
server/ · GET+POST 401 Auth
Default-Deny Loopback/Origin 403"]
  AI["Gemini 3 Flash / OpenRouter
Fallback: Flash-Lite -> Local Heuristics"] <--> API
  API <-->|"Vite /api Proxy"| UI["Companion WebView (:5173)
Live Telemetry · Static Pages Demo"]
  UI <--> CTRL["PulseG2 Controller
Default-NO Gate (4s/3s) · 16kHz PCM->WAV"]
  CTRL -->|"120ms Serialized BLE Queue"| SDK["@evenrealities/even_hub_sdk v0.0.16"]
  SDK <--> G2["Even Realities G2 /
evenhub-simulator (-g)"]
```

- **Frontend / HUD (`src/`):** TypeScript, Vite, `@evenrealities/even_hub_sdk` `^0.0.16`, 3-zone `576×288` layout, 6-item OS menu, LVGL Arabic-to-Latin/emoji sanitizer
- **Relay (`server/`):** Single-user Node HTTP relay with `.env` auto-loading, masked `/api/config`, fail-closed `TELEGRAM_OWNER_CHAT_ID`, and remote commands (`/brief`, `/cue`, `/shield`, `/vip`)
- **Voice & AI:** 16kHz mono PCM16LE → 44-byte RIFF/WAV `/api/stt` with Gemini / OpenRouter / deterministic local heuristic fallback
- **Verification (`tests/`):** `25/25` passing Vitest tests (`tests/backend.test.mjs`: 8, `tests/pulseg2.test.ts`: 17)

## Key Engineering Decisions

- **Fail-closed safety gate (default-NO):** Action Chips (`4s`), Voice Drafts (`4s`), and Smart Replies (`3s`) cancel on scroll or timeout with zero Telegram `sendMessage` calls. Untrusted message text only feeds structured JSON extraction and cannot invoke `/api/telegram/send` directly.
- **Hardened relay auth (commit `43f7cd9`):** Enforces `PULSEG2_RELAY_SECRET` on both `GET` and `POST` sensitive routes (`401`), denies non-loopback `Host` and foreign `Origin` (`403`, no wildcard CORS) when unset, and fails closed if `TELEGRAM_OWNER_CHAT_ID` is unconfigured.
- **Zero-key static demo mode:** Hosted on GitHub Pages (`gh-pages`) so reviewers can test the HUD and cancel flow without Telegram or Gemini keys.
- **Measured simulator latencies (live APIs):** Telegram `getMe`: `159ms`; AI triage (`n=5` Gemini 3 Flash trials): median `4.09s` (`3.79s–6.48s`); 3-tap gate mechanics: `0.77s`.

## Local Setup

```bash
git clone https://github.com/nadir-belarbi/pulse-g2.git
cd pulse-g2
npm install
cp .env.example .env
# Optional keys for Live Mode: TELEGRAM_BOT_TOKEN, TELEGRAM_OWNER_CHAT_ID,
# GEMINI_API_KEY (or OPENROUTER_API_KEY / OPENAI_API_KEY).
# Leave blank for deterministic local heuristic fallback.
npm run dev
```

In a second terminal, launch the EvenHub G2 simulator:

```bash
npm run simulate
```

*(On Windows, `START-SIMULATOR.bat` launches both together.)*

Run tests, typecheck + build, or package `.ehpk`:

```bash
npm test
npm run build
npm run pack
```

## Honest Limitations

Verified in `evenhub-simulator` (v0.9.5) with live Telegram and Gemini APIs; not yet tested on physical Even G2 hardware. Uses an opt-in Telegram Bot API priority lane (not personal MTProto) and a single-user local relay rather than a multi-tenant cloud service.

## License

MIT — see [LICENSE](./LICENSE).
