<div align="center">

<img src="assets/icon.svg" width="84" height="84" alt="Nodepain icon" />

# Nodepain

**Your computers, from any browser — and for your AI agents.**

Fast, private remote desktop for macOS, Windows, and Linux — streamed directly over your [Tailscale](https://tailscale.com) network with no cloud relay, no viewer app to install, and opt-in cross-device AI agent support (CLI & MCP).

[![Latest Release](https://img.shields.io/github/v/release/conman777/nodepain?label=Latest%20Alpha&color=2563eb)](https://github.com/conman777/nodepain/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/conman777/nodepain/total?label=Downloads&color=0f172a)](https://github.com/conman777/nodepain/releases)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-111827?logo=apple)
![Windows](https://img.shields.io/badge/Windows-64--bit-111827?logo=windows)
![Linux](https://img.shields.io/badge/Linux-x64%20AppImage-111827?logo=linux)

<p>
  <a href="https://github.com/conman777/nodepain/releases/latest"><strong>Download Latest Alpha →</strong></a>
  &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a>
  &nbsp;·&nbsp;
  <a href="#ai-agent-support-cli-mcp--openapi">AI Agents</a>
  &nbsp;·&nbsp;
  <a href="#why-openscreen">Compare</a>
  &nbsp;·&nbsp;
  <a href="#security--privacy">Security</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/conman777/nodepain/issues/new/choose">Report a bug</a>
</p>

<img src="assets/hero-preview.png" width="900" alt="Nodepain Computers Directory showing Mac, Windows, and Linux hosts" />

</div>

---

## Download

Get the latest installer for your OS on the **[Latest Release page](https://github.com/conman777/nodepain/releases/latest)**:

| Platform | Architecture | File to download |
| :--- | :--- | :--- |
| **macOS** | Apple Silicon (M1 or newer) | `Nodepain-<version>-arm64.dmg` |
| **Windows** | 64-bit (`x64`) | `Nodepain-Setup-<version>.exe` |
| **Linux** | 64-bit (`x64`) | `Nodepain-<version>.AppImage` |

> **First-run signing note (alpha):** Installers are not Apple-notarized or Windows-code-signed yet.
> - **macOS:** Drag Nodepain to **Applications**. On first launch, open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**. Then follow the setup window to allow **Screen Recording** and **Accessibility**. *(Intel Macs are not supported yet.)*
> - **Windows:** If SmartScreen shows *"Windows protected your PC"*, click **More info → Run anyway**.
> - **Linux:** Make the AppImage executable (`chmod +x Nodepain-*.AppImage`, or *Properties → Allow executing*) and run it.

---

## How It Works

1. **Install Nodepain** on any Mac, Windows PC, or Linux desktop you want to reach remotely.
2. **Sign in to Tailscale** — the built-in setup guide walks you through it so all traffic stays private between your own devices.
3. **Open your computer's link in any browser** (laptop, tablet, or phone) and approve the connection or enter your password.

---

## AI Agent Support (CLI, MCP & OpenAPI)

Nodepain lets local AI coding agents — **Claude Code, Codex, Gemini CLI, Cursor, Aider, VS Code Copilot, or your own scripts** — work across all of your Tailscale computers seamlessly.

<p align="center">
  <img src="assets/shot-ai-agents.png" width="880" alt="Nodepain cross-device AI agent control via CLI and MCP" />
</p>

```bash
nodepain list                        # see your computers and where agents are allowed
nodepain run build-pc 'npm test'     # run commands on macOS, Windows, or Linux
nodepain screenshot build-pc shot.jpg # capture a live screenshot from a desktop host
nodepain off build-pc                # revoke agent access remotely
```

- **Three ways to connect:** Built-in `nodepain` CLI (no Node install needed), an **MCP server** (`list_computers`, `run_command`, `screenshot`), or local **OpenAPI 3.1** HTTP routes (`GET /agent/openapi.json`).
- **Off by default, opt-in per computer:** Enable **Allow AI agents** only on machines you choose (such as build machines, test VMs, servers, or a Raspberry Pi) and leave it off on your personal daily driver.
- **Private & owner-only:** Only agents running on your own Tailscale devices can connect — cloud chat apps and guest viewers cannot access or toggle it.
- **Human-first & transparent:** If you're actively controlling a computer in a viewer session, the agent waits and immediately yields when you move, click, or type. Desktop hosts show a live notification (*"An AI agent is using this computer"*) and log every command.

---

## Screenshots

| Access & Approval Controls | Mobile Browser (iOS Safari / Android Chrome) |
| :---: | :---: |
| <img src="assets/shot-settings.png" alt="Nodepain host access, password, and Tailscale settings" /> | <img src="assets/shot-mobile.png" width="240" alt="Nodepain mobile browser Directory" /> |
| *Per-computer Tailscale access, approval mode, and unattended password settings.* | *Responsive browser UI on phones and tablets — no App Store download required.* |

---

## Why Nodepain?

| | **Nodepain** | TeamViewer / AnyDesk | Parsec | Chrome Remote Desktop |
| :--- | :---: | :---: | :---: | :---: |
| **No viewer app required (any browser)** | ✅ | ❌ | Limited | ✅ |
| **No third-party cloud relay (your Tailscale)** | ✅ | ❌ | ❌ | ❌ |
| **Built-in cross-device AI agents (CLI & MCP)** | ✅ | ❌ | ❌ | ❌ |
| **Native hardware H.264/SRTP (Mac & Win)** | ✅ | Proprietary | ✅ | VP8/VP9 |
| **Zero idle capture / CPU when unused** | ✅ | ❌ | ❌ | ❌ |
| **Built-in Files, Clipboard, Audio & Terminal** | ✅ | Partial | Partial | Partial |
| **No commercial-use nags / session limits** | ✅ | ❌ | Tiered | ✅ |

---

## Key Features

- **Native H.264/SRTP streaming** — Hardware-accelerated capture and encoding on macOS and Windows for crisp text and low-latency mouse & keyboard input.
- **Zero idle overhead** — When nobody is connected, screen capture, encoding, audio, and clipboard polling stay completely off.
- **Files, clipboard, sound & terminal** — Copy/paste text and files between your browser and host, stream host audio, or open a remote terminal in one click.
- **Desktop & mobile browsers** — Works in modern desktop browsers as well as iOS Safari and Android Chrome (touch input, pinch-to-zoom, and virtual keyboard).
- **Silent background updates** — Installed hosts check for updates automatically and never restart while someone is connected.

---

## Security & Privacy

- **Private by default:** All computer-to-computer traffic runs directly over your own Tailscale network. There is no Nodepain cloud server relaying your screen, files, or keystrokes.
- **Explicit access control:** Every viewer connection requires host approval, an unattended password you set, or a remembered device credential. AI agent access is off by default on every machine.
- **No background spying:** Screen capture and clipboard sync only run while an approved session is active.
- **Zero telemetry:** Nodepain does not send analytics or usage tracking.

---

## Platform Notes

- **macOS:** Requires Apple Silicon (M1 or newer). Uses native ScreenCaptureKit + VideoToolbox H.264/SRTP streaming.
- **Windows:** Uses native Windows capture + H.264/SRTP streaming with optional sign-in screen control.
- **Linux:** Uses desktop capture over WebRTC. For full remote mouse and keyboard control, use an **X11** session (Wayland sessions may restrict remote input and fall back to view-only).

---

## Feedback & Bugs

Found a bug or have a feature idea? Use **Report a bug** inside the viewer or **[open an issue](https://github.com/conman777/nodepain/issues/new/choose)**.
