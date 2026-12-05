<p align="center">
  <a href="https://stoicsoft.com/desktop"><img src="images/banner.png" alt="StoicSoft: One app to install, update and open every StoicSoft app." width="100%"></a>
</p>

<h1 align="center">StoicSoft</h1>

<p align="center"><strong>Install, update and open every StoicSoft app from one window, on macOS, Windows and Linux.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/stoicsoft-desktop-releases?label=latest&color=1D4E89"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-1D4E89">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://stoicsoft.com/desktop">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/stoicsoft-desktop-releases/issues">Report an issue</a>
</p>

---

StoicSoft is the free hub app for the StoicSoft desktop apps. It installs, updates, opens and removes every one of them from one list, keeps your licence keys in one place, and builds in the feedback boards and the community chat. It is for anyone who uses more than one StoicSoft app and wants one place to keep them current.

- **Checked downloads.** Every download is checked against the app's signature or checksum before it replaces anything, and an app that is running is never replaced without asking.
- **Free, no account.** The app costs nothing, and installing, updating and checking licence keys work without signing in.
- **Feedback from your AI tool.** Claude Code, Codex, Cursor, Gemini CLI and 13 more MCP clients can report bugs with screenshots and request features as you.

## Download

<!-- release:download -->
**Latest: [v1.7.0](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/tag/v1.7.0)**, released December 5, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`StoicSoft_1.7.0_aarch64.dmg`](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/download/v1.7.0/StoicSoft_1.7.0_aarch64.dmg) | 7 MB |
| macOS, Intel | [`StoicSoft_1.7.0_x64.dmg`](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/download/v1.7.0/StoicSoft_1.7.0_x64.dmg) | 8 MB |
| Windows on Arm, installer | [`StoicSoft_1.7.0_arm64-setup.exe`](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/download/v1.7.0/StoicSoft_1.7.0_arm64-setup.exe) | 5 MB |
| Windows installer | [`StoicSoft_1.7.0_x64-setup.exe`](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/download/v1.7.0/StoicSoft_1.7.0_x64-setup.exe) | 6 MB |
| Windows, MSI (managed installs) | [`StoicSoft_1.7.0_x64_en-US.msi`](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/download/v1.7.0/StoicSoft_1.7.0_x64_en-US.msi) | 7 MB |
| Linux, AppImage | [`StoicSoft_1.7.0_amd64.AppImage`](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/download/v1.7.0/StoicSoft_1.7.0_amd64.AppImage) | 86 MB |
| Linux, Debian and Ubuntu (.deb) | [`StoicSoft_1.7.0_amd64.deb`](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/download/v1.7.0/StoicSoft_1.7.0_amd64.deb) | 8 MB |
<!-- /release:download -->

On a Mac, pick the `aarch64` DMG for Apple silicon or the `x64` DMG for Intel; the Mac builds are signed and notarized by Apple. On Windows, use `x64-setup.exe`, or `arm64-setup.exe` on an Arm PC; the `.msi` is for managed installs. The Windows installer isn't code-signed yet, so SmartScreen may warn the first time: choose **More info**, then **Run anyway**. On Linux, make the AppImage executable (`chmod +x`) before you open it, or install the `.deb` on Debian and Ubuntu. The `.app.tar.gz` files are what the in-app updater downloads. The same builds are on [stoicsoft.com/desktop](https://stoicsoft.com/desktop).

Older versions are on the [Releases](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases) page.

<!-- release:notes -->
## What's new in 1.7.0

- **StoicSoft updates itself when you quit it.** A new version downloads in the background, also while StoicSoft runs with its window closed, and installs when you quit. The update popup, the sidebar and Settings → About say when it is ready, and **Restart to update** installs it at once.
- **Download updates automatically,** in Settings → About, is on. Turn it off to download updates only when you click **Install and restart**. Where an update would ask for an administrator password, it still waits for that button.
- **Buy for up to 20 devices.** You can buy an app or a bundle for up to 20 devices, and StoicSoft All Access is offered. These came with 1.6.0, which was not released on its own.
- **Your apps' updates wait for them to close.** An update of a StoicSoft app that is open waits until you close it, and StoicSoft's own updates get a popup.
- **A new program file name.** The app's program file is now `stoicsoft-desktop`; nothing you set up needs changing. On Windows, a taskbar pin made for 1.5.4 or earlier and the open app stay one button.

Recent releases:

- **1.5.4:** Settings → Agents shows the coding agents on this computer, with Switch agent and Back up my agents. The MCP entry agents use is now `stoicsoft_desktop`, and existing entries move over by themselves.
- **1.4.0:** StoicSoft for Linux, as an AppImage and a `.deb`.

[Full release notes](https://github.com/stoicsoft/stoicsoft-desktop-releases/releases/tag/v1.7.0)
<!-- /release:notes -->

## Features

### Your apps

- **Every StoicSoft app in one list.** Install any of them, update one or all at once, open, reveal or remove them. Each download is checked against its signature or checksum first.
- **Release notes before you update.** Each app's page shows its recent releases, screenshots included, with the release date of the version you have and of any update.
- **Installs the way each OS expects.** On Windows, StoicSoft runs each app's own installer quietly. On Linux, apps install as AppImages in `~/Applications` with an entry in your app menu and no administrator password.

### Licences and buying

- **Your licence keys.** Single-app, bundle and All Access keys side by side, with the apps they cover and the devices they use. Keys your other StoicSoft apps already use are found on this computer and added in one click, and a store key can be fetched with your receipt's email and order number.
- **Bundles and buying.** Compare bundles, see what you already own, and buy from the app.
- **Kept in your system's secure store.** Licence keys and your sign-in live in the Keychain on a Mac, Credential Manager on Windows and the system keyring on Linux.

### Feedback, community and agents

- **Feedback boards, built in.** Browse requests for one app or all of them, vote, comment and post.
- **An MCP server for your AI tool.** Through `stoicsoft_desktop`, Claude Code, Codex, Cursor, Gemini CLI and 13 more MCP clients can report bugs with screenshots, request features, comment and vote as you. Settings has the setup for each.
- **Settings → Agents.** See the coding agents on this computer and the default agent and model your StoicSoft apps share. Switch agent carries your MCP servers, permissions, skills, commands and instructions from one agent to another, and Back up my agents keeps a copy you can restore; both need a paid StoicSoft licence.
- **Chat, the newsletter and betas.** Community chat and the newsletter with one email-code sign-in, and the beta programmes that are open, such as 1DevTool on your phone.
- **Talks only to StoicSoft.** Licence checks, release notes and sign-in go through StoicSoft's own services, and the app holds no API keys.

## Updates

StoicSoft updates itself. It reads `latest.json` from the latest release and verifies each update's `.sig` signature before installing. Since 1.7.0, a new version downloads in the background and installs when you quit. Only published releases are served; drafts are not.

## System requirements

- **macOS:** 12 Monterey or later, on Apple silicon or Intel.
- **Windows:** Windows 10 or 11, on x64 or Arm.
- **Linux:** Ubuntu 22.04 or later, or a similar distribution, on x64.

## Pricing

The StoicSoft app is free. The apps it installs are sold separately, $29 once each for one device with 12 months of updates, or in bundles such as StoicSoft Complete, all twelve paid apps for $199. See [stoicsoft.com/pricing](https://stoicsoft.com/pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/stoicsoft-desktop-releases/issues)
- **Feedback and feature requests:** [feedback.stoicsoft.com](https://feedback.stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
