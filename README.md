<!-- BEAUTIFIED -->

<p align="center">
  <img src="assets/logo.png" alt="BBT Automator" width="96" height="96" />
</p>

<h1 align="center">BBT Automator</h1>

<p align="center">
  <strong>Desktop workflow automation for recording, validating, and replaying browser tasks across local BitBrowser profiles.</strong>
  <br />
  <em>Local-first · Visual workflows · Guarded batch execution · Evidence-driven diagnostics</em>
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Quick_Start-0F766E?style=for-the-badge" alt="Quick Start" /></a>
  <a href="https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest"><img src="https://img.shields.io/badge/Download-2563EB?style=for-the-badge" alt="Download" /></a>
  <a href="https://github.com/lwx25799/bitbrowser-tool-releases/releases"><img src="https://img.shields.io/badge/Release_Notes-7C3AED?style=for-the-badge" alt="Release Notes" /></a>
</p>

<p align="center">
  <a href="https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest"><img src="https://img.shields.io/github/v/release/lwx25799/bitbrowser-tool-releases?style=flat&amp;label=release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/license-Source_Available-F59E0B?style=flat" alt="Source Available License" />
  <img src="https://img.shields.io/badge/Windows-x64_%7C_ARM64-0078D6?style=flat&amp;logo=windows&amp;logoColor=white" alt="Windows x64 and ARM64" />
  <img src="https://img.shields.io/badge/macOS-Apple_Silicon-000000?style=flat&amp;logo=apple&amp;logoColor=white" alt="macOS Apple Silicon" />
</p>

<p align="center">
  English · <a href="README-zh.md">中文</a>
</p>

> [!NOTE]
> This is the official BBT Automator release repository. It distributes installers, update signatures, the `latest.json` updater manifest, and release notes. Source code and development guides are maintained separately and are not mirrored here.

## Features

| Feature | Description |
| --- | --- |
| Local profile orchestration | Connects to the loopback-only BitBrowser Local API to list, filter, open, close, and arrange existing profiles without editing their fingerprint or proxy configuration. |
| Recorder and visual workbench | Records real page actions through Playwright over CDP and lets you edit linear or graph workflows, including locators, values, targets, branches, loops, and manual-takeover steps. |
| Enforced execution gates | Requires side-effect-free dry-resolve and a current single-profile dry-run approval before batch execution can start. |
| Per-profile data and secrets | Imports Excel or CSV variable rows, supports values from variables, secrets, previous outputs, and manual input, and encrypts secrets at rest. |
| Failure-isolated batch runs | Schedules profiles through locks and worker slots so one profile failure does not stop unrelated profiles; concurrency guidance and window arrangement are built in. |
| Evidence and recovery | Captures redacted network evidence and preserves structured reports, logs, screenshots, run records, checkpoints, and redacted debug exports for diagnosis and controlled resume. |

## Quick Start

### Requirements

- Install and start the BitBrowser desktop client.
- Enable BitBrowser Local API.
- Use Windows x64, Windows ARM64, or macOS on Apple Silicon.

### Download and install

Download the current installer from the [latest release](https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest).

| Platform | Release asset | Installation |
| --- | --- | --- |
| Windows x64 | File ending in `_x64-setup.exe` | Run the matching NSIS installer. |
| Windows ARM64 | File ending in `_arm64-setup.exe` | Run the matching NSIS installer. |
| macOS Apple Silicon | File ending in `_aarch64.dmg` | Open the DMG and drag **BBT Automator** into Applications. |

The current macOS release is ad-hoc signed and is not notarized. If Gatekeeper blocks the first launch, first try to open the app, then go to **System Settings → Privacy & Security** and click **Open Anyway**.

If you downloaded the installer from the official release page, you can remove the quarantine attribute from this app only:

```bash
xattr -dr com.apple.quarantine "/Applications/BBT Automator.app"
```

If macOS reports insufficient permissions, run:

```bash
sudo xattr -dr com.apple.quarantine "/Applications/BBT Automator.app"
```

This command removes only the quarantine attribute from **BBT Automator**. It does not repair a damaged app and does not replace verifying that the installer came from the official release page.

The current release matrix does not produce Intel macOS or Linux installers. BBT Automator works with profiles already managed by BitBrowser; it does not replace the BitBrowser client.

## Usage

### Connect and select profiles

Open **BitBrowser Environments**, connect to the local client, refresh the profile list, and narrow the target set by group, status, or search. The default endpoint is `http://127.0.0.1:54345`.

### Record and edit a workflow

Create a workflow, choose one test profile, record the browser actions, and review the generated steps. The workbench supports ordinary pages, tabs, extension pages or popups, data extraction, screenshots, page-context HTTP requests, graph branches, loops, and manual takeover.

### Pass the execution gates

Run **Verify sample** to perform dry-resolve without click, fill, select, upload, or submit side effects. A failed report blocks execution. A warning requires explicit confirmation before a single-profile dry run, while batch execution requires a valid dry-run approval for the current workflow hash and variable-set content.

### Run the batch and inspect evidence

Select the run profiles and concurrency, then start the approved workflow. Results remain isolated per profile. Use run logs, validation reports, screenshots, and checkpoints to diagnose failures or decide whether a resume is safe.

## Configuration

Runtime settings are stored in the operating system's application-data directory and are edited through the app.

| Setting | Purpose | Default |
| --- | --- | --- |
| BitBrowser Local API host | Restricts provider access to the local machine | `127.0.0.1` |
| BitBrowser Local API port | Selects the local BitBrowser service port | `54345` |
| Interface language | Selects English or Simplified Chinese UI text | `en-US` |
| Theme | Selects light or dark workspace styling | `light` |
| Window auto-arrange | Tiles BitBrowser windows after open, close, and batch operations | `on` |
| Batch open mode | Uses BitBrowser's queue for paced profile launches | `safe` |
| Batch open concurrency | Derives a machine-aware launch limit or accepts an explicit value | `auto` |
| Update mode | Leaves update checks under explicit user control | `manual` |
| Close behavior | Asks whether the app should exit or remain available | `ask` |

## Updates and Release Notes

Update checks default to manual. Packaged builds can read the signed updater manifest from this repository, and automatic startup checks can be enabled in the app settings.

- [Latest installer](https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest)
- [All releases and changelogs](https://github.com/lwx25799/bitbrowser-tool-releases/releases)

## Local Data and Security

- BBT Automator talks to BitBrowser through the loopback-only Local API.
- Workflows, approvals, run records, settings, and evidence remain in the local application-data directory.
- Saved secrets are encrypted at rest and are decrypted only at the minimum execution boundary that needs them.
- Redacted debug exports are scanned before writing and fail closed when sensitive content is detected.

## License

BBT Automator is distributed under the **BBT Automator Source Available License**. It is source available, not open source. Commercial use requires a separately negotiated commercial license. The legal texts supplied with the source distribution are Version 1.0 attorney-review drafts.

---

<p align="center">
  BitBrowser is owned by its rights holder and is not affiliated with BBT Automator.
</p>
