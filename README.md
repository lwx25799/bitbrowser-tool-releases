<div align="center">

<img src="assets/logo.png" alt="BBT Automator" width="96" height="96" />

# BBT Automator

**编排 BitBrowser 指纹浏览器的桌面自动化工作台**<br/>
**Desktop automation workbench for BitBrowser fingerprint profiles**

[![Latest Release](https://img.shields.io/github/v/release/lwx25799/bitbrowser-tool-releases?label=latest&color=24C8DB)](https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest)
![Windows](https://img.shields.io/badge/Windows-x64-0078D6?logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-000000?logo=apple&logoColor=white)
![License](https://img.shields.io/badge/license-Proprietary-red)

[下载 / Download](https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest) ·
[安装 / Install](#安装--installation) ·
[更新日志 / Changelog](https://github.com/lwx25799/bitbrowser-tool-releases/releases)

</div>

---

> **关于本仓库 / About this repository**
>
> 这是 BBT Automator 的**官方发布仓库**，仅用于分发各平台安装包与自动更新清单（`latest.json`）。**源代码不在此仓库，且为专有软件（保留所有权利）。**
>
> This is the **official release repository** for BBT Automator. It hosts platform installers and the auto-update manifest (`latest.json`) only. **Source code is not published here; the software is proprietary (all rights reserved).**

## 简介 / Overview

**BBT Automator** 是一款桌面应用，连接你本机已安装的 [BitBrowser](https://www.bitbrowser.cn/)（指纹浏览器），把重复的网页操作录制成可视化工作流，校验后在多个浏览器环境上批量回放执行。

**BBT Automator** is a desktop app that connects to your local [BitBrowser](https://www.bitbrowser.cn/) (anti-detect browser) install, records repetitive web actions into visual workflows, and replays them across multiple browser profiles after validation.

## 功能 / Features

| 中文 | English |
| --- | --- |
| 连接并管理本机已有 BitBrowser 环境（读取 / 打开 / 关闭） | Connect and manage existing local BitBrowser profiles (list / open / close) |
| 录制浏览器操作，支持实时回看 | Record browser actions with live preview |
| 可视化流程图编辑，配套脚本/代码视图 | Visual flow-graph editor with a companion code view |
| 先校验、再试运行、最后批量多环境执行 | Validate, dry-run, then batch-run across profiles |
| 工作流模板与崩溃恢复 | Workflow templates and crash recovery |
| Windows 与 macOS 内置自动更新 | Built-in auto-update on Windows and macOS |

## 下载 / Download

前往 **[最新发布页 / Latest release](https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest)**，按平台选择安装包：

Head to the **[latest release](https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest)** and pick the installer for your platform:

| 平台 / Platform | 文件 / Asset |
| --- | --- |
| Windows 10/11 (x64) | `BBT.Automator_<版本>_x64-setup.exe` |
| macOS (Apple Silicon / M 系列) | `BBT.Automator_<版本>_aarch64.dmg` |

> 暂不支持 Intel 芯片的 Mac 与 Linux。<br/>
> Intel-based Macs and Linux are not supported yet.

## 系统要求 / Requirements

- 本机已安装并运行 **BitBrowser** 客户端（BBT Automator 通过其本地 API 工作）。<br/>
  A running local **BitBrowser** client — BBT Automator talks to its Local API.
- **Windows** 10 / 11（64 位），或 **macOS** on Apple Silicon（M1 及以上）。<br/>
  **Windows** 10/11 (64-bit), or **macOS** on Apple Silicon (M1 or later).

## 安装 / Installation

### Windows

下载并运行 `*_x64-setup.exe`，按提示完成安装。<br/>
Download and run the `*_x64-setup.exe` installer, then follow the prompts.

### macOS (Apple Silicon)

1. 下载 `*_aarch64.dmg`，打开后将 **BBT Automator** 拖入「应用程序」。<br/>
   Open the `*_aarch64.dmg` and drag **BBT Automator** into Applications.
2. 当前 macOS 版本为 **ad-hoc 签名、未经 Apple 公证**，首次打开会被系统拦截。任选其一放行：<br/>
   The macOS build is **ad-hoc signed and not notarized**, so the first launch is blocked. Allow it either way:
   - 「系统设置 → 隐私与安全性」，找到被拦截的提示并点 **仍要打开**；或<br/>
     System Settings → Privacy & Security → click **Open Anyway**; or
   - 在终端执行 / run in Terminal:
     ```bash
     xattr -cr "/Applications/BBT Automator.app"
     ```

## 自动更新 / Auto-update

应用内置更新器，会从本仓库的 `latest.json` 检查新版本并提示升级，无需手动重新下载。<br/>
The app ships with a built-in updater that checks `latest.json` in this repository and prompts you to upgrade — no manual re-download needed.

## 更新日志 / Changelog

每个版本的具体变更见对应的 **[Release 说明](https://github.com/lwx25799/bitbrowser-tool-releases/releases)**。<br/>
Per-version changes are documented on the **[Releases page](https://github.com/lwx25799/bitbrowser-tool-releases/releases)**.

## 许可 / License

专有软件，版权所有 **© 2026 lwx25799，保留所有权利**。本仓库仅用于分发可执行安装包；未经版权人书面许可，不授予使用、复制、修改或再分发源代码的任何权利。

Proprietary software. **© 2026 lwx25799. All rights reserved.** This repository distributes executable installers only; no rights to use, copy, modify, or redistribute the source code are granted without the copyright holder's written permission.

---

<div align="center">
BitBrowser 为其各自所有者的产品，与 BBT Automator 相互独立。<br/>
BitBrowser is a product of its respective owner and is independent of BBT Automator.
</div>
