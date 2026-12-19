<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="design/brand/logo/butler-app-icon.svg">
  <img alt="Butler 2.0" src="design/brand/logo/butler-primary.svg" height="96">
</picture>

<h3>Your own butler, on every screen you own.</h3>

<p>Save anything from any app. Butler organizes it, remembers it, and lives as a little pet on your phone and laptop that can talk to each other.<br>Self-hosted: your data stays on a server you control.</p>

<p>
  <a href="https://github.com/Anasabubakar/Butler-2.0/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Anasabubakar/Butler-2.0/ci.yml?branch=main&style=for-the-badge&label=CI&logo=githubactions&logoColor=white"></a>
  <a href="https://github.com/Anasabubakar/Butler-2.0/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Anasabubakar/Butler-2.0?style=for-the-badge&color=6D28D9&logo=github"></a>
  <a href="#license"><img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0-blue?style=for-the-badge"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-16A34A?style=for-the-badge"></a>
</p>

<p>
  <img alt="Android" src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="Linux GNOME" src="https://img.shields.io/badge/Linux_(GNOME)-4A86CF?style=flat-square&logo=gnome&logoColor=white">
  <img alt="Web" src="https://img.shields.io/badge/Web-111827?style=flat-square&logo=googlechrome&logoColor=white">
  <img alt="Deno" src="https://img.shields.io/badge/Deno-000000?style=flat-square&logo=deno&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-ready-6D28D9?style=flat-square">
</p>

<p>
  <a href="#-quick-start"><b>Quick start</b></a> ·
  <a href="#-features"><b>Features</b></a> ·
  <a href="#-screenshots"><b>Screenshots</b></a> ·
  <a href="docs/self-hosting.md"><b>Self-hosting guide</b></a> ·
  <a href="ROADMAP.md"><b>Contributor roadmap</b></a> ·
  <a href="CONTRIBUTING.md"><b>Contributing</b></a>
</p>

<img src="docs/images/little-butler.png" alt="Little Butler idling, thinking, working and finishing a task" width="560">

<br><br>

<img src="docs/images/home-light.png" alt="Butler's home screen: greeting, Ask Butler box, recent saves, inbox, collections, automations and devices" width="100%">

</div>

---

## 🔥 News

- **[2026-10-26]** **v0.2.0**, the first tagged release: a native Android app that works offline, a new Bento-style website in light and dark, collections named by real topic, and Butler's own voice. [Release notes →](CHANGELOG.md#v020-2026-10-26)
- **[2026-10-23]** **Connections, recipes and automations.** Plug in any MCP server (Zapier, Notion, GitHub…), save instructions as recipes, and run them on a schedule, on new email, or from a webhook. 🧩
- **[2026-10-22]** **Control your laptop from your phone**, clipboard history, and AI that falls back across Gemini, OpenRouter, Groq and OpenAI. 💻
- **[2026-10-20]** Butler 2.0 begins: save from any app, the Little Butler pet on Android and GNOME, morning brief, price watch, clipboard sync and more. 🚀

## ✨ What is Butler?

Most "save for later" apps are a pile you never open again. Butler is different in three ways:

1. **It does the sorting.** Share a TikTok, a GitHub repo, a screenshot or a recipe link and Butler reads it, writes a title and summary, and files it under what it is actually about. Search by meaning, not just by words, or just ask: *"what was that jollof recipe I saved?"*
2. **It lives on your devices.** Little Butler peeks from the edge of your phone and laptop screens. Tap it to save, copy, analyze or translate what you're looking at, send it to your other device, or tell it what to do in plain words.
3. **It's yours.** Butler runs on one small server you own (a free cloud VM works). Your saves, files and accounts never sit in someone else's database.

## 🚀 Features

<table>
<tr>
<td width="50%" valign="top">

### 📥 Save and find
- **Share → Save to Butler** from any Android app, or tap the pet on the laptop
- AI **titles, summaries, tags and topic collections**
- **Search by meaning** and **find similar**
- **Ask your library** questions, with sources
- **Video notes**: key points from YouTube videos
- **Price watch**, **dead-link rescue**, **share a note** by secret link

</td>
<td width="50%" valign="top">

### 🐾 A pet on every screen
- **Little Butler** peeks from the screen edge on Android and GNOME
- **Save, Copy, Analyze, Solve, Translate** whatever is on screen
- **Ask Butler** by typing or talking
- Taps, swipes and types for you, step by step, and **stops before paying, sending or deleting**
- Works **offline** on Android and syncs later

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔁 Devices that talk
- **Send to laptop / phone**: links, text, screenshots, files
- **Clipboard sync** both ways, plus **clipboard history** on the laptop
- **Ring my phone** (even on silent) and ring my laptop
- **Control the laptop from the phone**, with a secret word and a kill switch

</td>
<td width="50%" valign="top">

### ⚡ Automate
- **Connections (MCP)**: Zapier, Notion, GitHub or your own server
- **Recipes** you run by name, **on a schedule**, **on new email**, or **from a webhook**
- Anything that sends, changes or deletes **waits for your yes**
- **Morning brief**, **weekly recap**, reminders, focus timer, spending log
- **Google Calendar, Gmail and Drive backups**

</td>
</tr>
</table>

Every feature, with its settings, is in **[docs/features.md](docs/features.md)**. Butler in Telegram: **[docs/telegram.md](docs/telegram.md)**.

## 📸 Screenshots

<div align="center">

<img src="docs/images/phone-dark.png" alt="Butler on a phone in dark mode: home, library, recipes and inbox" width="100%">
<sub><b>Phone, dark mode</b>: home, library, recipes and inbox</sub>

<br><br>

<img src="docs/images/library-light.png" alt="The library: everything saved, grouped by topic, with search by words or by meaning" width="100%">
<sub><b>Library</b>: grouped by real topic, searchable by meaning</sub>

<br><br>

<details>
<summary><b>More: every page in dark mode</b></summary>
<br>
<img src="docs/images/pages-dark.png" alt="Recipes, automations, integrations, inbox, Ask Butler, devices, settings and home in dark mode" width="100%">
</details>

</div>

<sub>Screenshots use sample data.</sub>

## 📱 Platforms

| Platform | Status | How |
|---|---|---|
| 🌐 **Web** (any browser) | ✅ Ready | The website your server hosts |
| 🤖 **Android** 8+ | ✅ Ready | Native app with offline library and the floating pet ([guide](docs/android.md)) |
| 🐧 **Linux** (GNOME 46 to 48) | ✅ Ready | GNOME Shell extension ([guide](desktop/gnome/README.md)) |
| 🍎 **iPhone / iPad** | 🗺️ Planned | See the [roadmap](#-roadmap) |
| 🍏 **macOS** | 🗺️ Planned | See the [roadmap](#-roadmap) |

Which feature works on which device: [docs/platforms.md](docs/platforms.md).
| 🪟 **Windows** 10 and 11 | 🧪 Built, not yet tried on a real PC | Desktop app with the same pet ([guide](desktop/windows/README.md)) |

## 🏁 Quick start

Butler is self-hosted: you run your own copy on a Linux server with Docker. An Oracle Cloud Always Free VM is enough. You need a domain name you can point at it.

```sh
# 1. Get Docker and the code
curl -fsSL https://get.docker.com | sudo sh
git clone https://github.com/Anasabubakar/Butler-2.0.git && cd Butler-2.0/deploy

# 2. Fill in your settings
cp .env.example .env                 # your domain and a database password
cp butler.env.example butler.env     # tokens, password hash, AI keys
openssl rand -hex 32                 # run twice: one for BUTLER_TOKEN, one for SESSION_SECRET
docker compose run --rm butler run server/hash-password.ts   # paste the result as BUTLER_PASSWORD_HASH

# 3. Start it
docker compose up -d --build
```

Open `https://butler.yourdomain.com` and sign in. Caddy gets the HTTPS certificate on its own.

Then install the apps:

- **Android:** download `butler-<version>-android.apk` from the [latest release](https://github.com/Anasabubakar/Butler-2.0/releases/latest), open it, and enter your server's save URL and `BUTLER_TOKEN`. [Full guide →](docs/android.md)
- **Linux (GNOME):** download `butler-<version>-gnome-extension.zip` from the same release, then `gnome-extensions install butler-*-gnome-extension.zip` and log out and back in. [Full guide →](desktop/gnome/README.md)
- **Windows:** download `butler-<version>-windows-setup.exe` from the same release, open it (SmartScreen: More info → Run anyway), and enter your server address and `BUTLER_TOKEN`. [Full guide →](desktop/windows/README.md)

The **[self-hosting guide](docs/self-hosting.md)** covers opening ports, automatic deploys from GitHub, running a local AI model instead of a cloud one, connecting Google, backups and restoring.

### AI providers

Butler uses AI for two jobs, set in `butler.env`:

| Job | Options |
|---|---|
| **Organizing saves** (titles, summaries, tags, collections) | Anthropic Claude (`ANTHROPIC_API_KEY`), or a free local model through Ollama (`BUTLER_AI=local`, slower on a CPU-only server) |
| **Talking and seeing** (Ask Butler, video notes, search by meaning, Analyze/Solve/Translate) | Google Gemini (`GEMINI_API_KEY`), falling back to OpenRouter, Groq or OpenAI keys in the order of `BUTLER_AI_ORDER` |

## 🏗 How it works

```mermaid
flowchart LR
  subgraph devices[Your devices]
    A[🤖 Android app<br/>+ floating pet]
    G[🐧 GNOME pet]
    X[🪟 Windows pet]
    W[🌐 Website]
  end
  subgraph server[Your server]
    C[Caddy<br/>HTTPS]
    S[Butler server<br/>Deno + TypeScript]
    P[(PostgreSQL)]
    F[(Saved files)]
  end
  A <--> C
  G <--> C
  X <--> C
  W <--> C
  C <--> S
  S <--> P
  S <--> F
  S --> AI[AI providers<br/>Gemini · OpenRouter · Groq<br/>OpenAI · Claude · Ollama]
  S --> GA[Google<br/>Calendar · Gmail · Drive]
  S --> M[MCP servers<br/>Zapier · Notion · …]
```

- **Devices never talk to each other directly.** Each one checks in with your server, which holds messages, reminders and clipboard copies until the right device picks them up. That's how a phone in your pocket and a laptop at home stay in step.
- **Saving is instant; thinking happens later.** A save is stored at once and organized in the background, so a slow AI model never makes you wait.
- **Anything risky asks first.** Sending email, running a tool that changes something, or acting on your laptop needs your yes. Saved content and tool replies are treated as data, never as instructions.

### Repository layout

| Path | What it is |
|---|---|
| [`server/`](server/) | The Butler server (Deno): saves, library API, sign-in, AI, recipes, devices, and serving the website |
| [`db/migrations/`](db/migrations/) | Postgres schema, applied when the server starts |
| [`web/`](web/) | The website (Vite + TypeScript), light and dark |
| [`android/`](android/) | Android app (Kotlin, Jetpack Compose): offline library, Share menu, floating pet |
| [`desktop/gnome/`](desktop/gnome/) | The GNOME Shell pet extension |
| [`desktop/windows/`](desktop/windows/) | The Windows pet (Electron) |
| [`deploy/`](deploy/) | Docker Compose for a server: Postgres, Butler, Caddy, backups |
| [`design/`](design/) | Brand guide, logo masters and the Little Butler sprite kit |
| [`tests/`](tests/) | Unit tests |
| [`docs/`](docs/) | Guides: [self-hosting](docs/self-hosting.md), [features](docs/features.md), [Android](docs/android.md) |

## 🗺 Roadmap

- [x] Save from any app, AI organizing, search by meaning
- [x] Little Butler pet on Android and GNOME
- [x] Phone and laptop talking: send, clipboard sync, ring, remote control
- [x] MCP connections, recipes and automations
- [x] Native offline Android app
- [ ] One-command installer and a setup page, so self-hosting takes minutes
- [ ] Signed release APK and an F-Droid listing
- [x] Windows desktop pet (built; first real-PC test pending)
- [ ] macOS desktop pet
- [ ] iPhone app (Share extension first; iOS doesn't allow a floating pet over other apps)
- [ ] "Hey Butler" wake word
- [ ] Sign in to MCP servers with OAuth

Ideas and votes are welcome in [Issues](https://github.com/Anasabubakar/Butler-2.0/issues).

## 🤝 Pick your first contribution

Help someone save an item on one device and reliably find it on another.

| Experience | A place to start |
| --- | --- |
| Beginner | [Document an Android share-to-search walkthrough](https://github.com/Anasabubakar/Butler-2.0/issues/100) |
| Intermediate | [Test share handling with Unicode titles](https://github.com/Anasabubakar/Butler-2.0/issues/104) |
| Advanced | [Make repeated transfer delivery safe to retry](https://github.com/Anasabubakar/Butler-2.0/issues/109) |

Check the issue is open, leave a comment and follow the [contributor guide](CONTRIBUTING.md). See [all ten starting points](ROADMAP.md) or [browse open issues](https://github.com/Anasabubakar/Butler-2.0/issues).

## 🤝 Contributing

Bug reports, device test results and pull requests are all welcome. Start with **[CONTRIBUTING.md](CONTRIBUTING.md)** for setup, tests and how releases are made. Found a security problem? Please follow **[SECURITY.md](SECURITY.md)** instead of opening an issue.

### Contributors

<a href="https://github.com/Anasabubakar/Butler-2.0/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Anasabubakar/Butler-2.0" alt="Contributors">
</a>

### Star history

<a href="https://star-history.com/#Anasabubakar/Butler-2.0&Date">
  <img src="https://api.star-history.com/svg?repos=Anasabubakar/Butler-2.0&type=Date" alt="Star history chart" width="600">
</a>

## 🙏 Built with

[Deno](https://deno.com) · [PostgreSQL](https://www.postgresql.org) · [Caddy](https://caddyserver.com) · [Vite](https://vite.dev) · [Jetpack Compose](https://developer.android.com/compose) · [GNOME Shell](https://gjs.guide) · [Model Context Protocol](https://modelcontextprotocol.io) · [Ollama](https://ollama.com) · [Inter](https://rsms.me/inter/) and [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif)

## License

Butler's code is free software under the [GNU Affero General Public License v3.0](LICENSE). You can use, change and share it. If you run a changed Butler as a service for other people, you have to share your changes with them too.

The Butler 2.0 logos in `design/brand/` and the Little Butler character in `design/little-butler/` are not covered by that license. They stay © Anas Abubakar, all rights reserved. You can use them unchanged to run or talk about Butler, but not for your own product or a fork with a different name.

<div align="center">
<br>
<sub>Made with care by <a href="https://github.com/Anasabubakar">@Anasabubakar</a> and Little Butler.</sub>
</div>
