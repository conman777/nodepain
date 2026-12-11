<div align="center">

# Nodepain

**Control a remote computer from your browser over Tailscale.**

[Download the alpha](https://github.com/conman777/nodepain/releases/latest) · [Watch the 32-second demo](https://cdn.jsdelivr.net/gh/conman777/nodepain@0cd78d8/assets/nodepain-demo.mp4) · [Get started](#install) · [Screenshots](#screenshots)

[![Nodepain remote desktop. A Mac browser controls a Windows PC over Tailscale. Play the demo.](assets/remote-desktop.png)](https://cdn.jsdelivr.net/gh/conman777/nodepain@0cd78d8/assets/nodepain-demo.mp4)

</div>

Dad calls. His printer has disappeared again. You open a link on your Mac, he clicks **Allow control** on his PC, and you’re looking at the same screen. You pick the right printer together and hear the page come through over the phone.

When you visit on Sunday, you can sit down for coffee.

Both devices need to be able to reach each other over [Tailscale](https://tailscale.com). Install Nodepain only on the computer you want to control.

## Download

| Computer to control | Installer | What to expect |
| --- | --- | --- |
| Mac | [Apple silicon · DMG](https://github.com/conman777/nodepain/releases/download/v0.1.820/Nodepain-0.1.820-arm64.dmg) | M1 or newer. Intel Macs are unsupported. |
| Windows | [64-bit · EXE](https://github.com/conman777/nodepain/releases/download/v0.1.820/Nodepain-Setup-0.1.820.exe) | Windows x64. Use the setup installer for automatic updates. |
| Linux | [64-bit · AppImage](https://github.com/conman777/nodepain/releases/download/v0.1.820/Nodepain-0.1.820.AppImage) | Experimental. Use a graphical X11 session for the best chance of full control. |

[Latest release and update notes](https://github.com/conman777/nodepain/releases/latest) · [Download the animated demo](https://raw.githubusercontent.com/conman777/nodepain/main/assets/nodepain-demo.mp4)

**This is an alpha.** The Mac build is locally signed and has no Apple notarization. The Windows installer has no publisher signature. You may see operating system warnings. Download only from this repository’s official releases. Start with a computer you can access in person during setup.

## Install

1. Install [Tailscale](https://tailscale.com/download) on both devices. Sign in and confirm that the viewer can reach the host on your private network.
2. Install Nodepain on the computer you want to control. Open it and follow the permission checks. Leave **Password or approval** selected for your first session.
3. Open the private link from Nodepain in Chrome on the other device. Choose the computer. Have someone at the host check the device name and click **Allow control**. A trusted viewer can see the whole screen and operate the mouse and keyboard.
4. When you’re done, disconnect. For your own unattended computer, set a password on the host before you leave.

<details>
<summary>First launch on Mac, Windows and Linux</summary>

- **Mac** — Drag Nodepain into Applications. If macOS blocks the first launch, review the warning under System Settings → Privacy & Security. Grant Screen Recording and Accessibility to Nodepain. Reopen the app if prompted.
- **Windows** — Review any SmartScreen and firewall prompts. Optional sign-in screen control and microphone support can require additional administrator approval. You can start with ordinary desktop control.
- **Linux** — Make the AppImage executable in its file properties. If Ubuntu 24.04 reports a missing FUSE library, the package is `libfuse2t64`. Wayland can require screen selection and restrict remote input. Some sessions may be view-only.
- **Viewer** — Desktop Chrome is the primary target. Phone and tablet controls are available in the browser and still undergoing device testing.

</details>

## Screenshots

### Help someone at their desktop

The browser toolbar stays above the remote desktop. Open an app, type into it or switch to view-only when the person at the computer takes over.

![Windows Start menu open with the pointer over Settings in a Nodepain browser session](assets/remote-control.png)

### Pick up work you left behind

Open Files to transfer a document, copy text between computers or use the terminal alongside the desktop. These screenshots show a real session from a Mac to a Windows 11 test machine running Nodepain 0.1.820.

![Nodepain Files panel showing a completed upload to the remote PC](assets/remote-files.png)

### Reach more than one computer

Switch between computers in tabs or open **Multi View** to see them side by side. Each computer checks access separately. On supported Mac and Windows sessions, **Privacy mode** blanks the physical display while you keep working.

![Nodepain directory showing available computers](assets/hero-preview.png)

<details>
<summary>Phone controls and device settings</summary>

| Connect from your phone | Manage access on each computer |
| --- | --- |
| <img src="assets/shot-mobile.png" width="230" alt="Nodepain computer list in a phone browser"> | <img src="assets/shot-settings.png" width="660" alt="Password, approval and account options on the host"> |

</details>

## Access and privacy

- Keep private links and passwords to yourself. Approve a request only when you recognise the device and expect the connection.
- Review recent connections, forget a remembered browser or restrict access to specific Tailscale accounts in **Who can connect**.
- Nodepain uses your Tailscale network. There is no separate Nodepain account or Nodepain cloud relay for your desktop.
- Installed hosts check for updates and normally wait for a viewing session to finish before restarting.

## Optional AI agents

**Off by default.** If you use a local coding agent such as Codex or Claude Code, you can give it access to a specific test machine. An enabled agent can run commands as the signed-in user, see the desktop and control input. Enable it only where you trust it with that access.

<details>
<summary>How agent access works</summary>

On a computer you own, open **Who can connect** and select **Allow AI agents**. Only your own Tailscale devices can use this access. Local tools can connect through the CLI, MCP or OpenAPI. Review activity in **Agents** and turn the setting off on each computer when finished.

![Nodepain AI agent permission on a single computer](assets/shot-ai-agents.png)

</details>

## Feedback

[Report a bug or suggest a feature](https://github.com/conman777/nodepain/issues/new/choose). Include your Nodepain version, both operating systems, the viewer browser and what you expected to happen. Remove private links, account details, passwords and terminal output before posting.

This repository distributes installers and documentation for the public alpha. The application source is private.
