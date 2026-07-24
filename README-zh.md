<!-- BEAUTIFIED -->

<p align="center">
  <img src="assets/logo.png" alt="BBT Automator" width="96" height="96" />
</p>

<h1 align="center">BBT Automator</h1>

<p align="center">
  <strong>面向本机 BitBrowser 环境的桌面工作流自动化工具，支持录制、校验和批量回放浏览器任务。</strong>
  <br />
  <em>本地优先 · 可视化工作流 · 受控批量执行 · 基于证据的故障诊断</em>
</p>

<p align="center">
  <a href="#快速开始"><img src="https://img.shields.io/badge/Quick_Start-0F766E?style=for-the-badge" alt="Quick Start" /></a>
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
  <a href="README.md">English</a> · 中文
</p>

> [!NOTE]
> 这是 BBT Automator 官方发布仓库，用于分发安装包、更新签名、`latest.json` 更新清单和发布说明。源代码与开发指南在其它位置维护，不在本仓库同步。

## 功能特性

| 功能 | 说明 |
| --- | --- |
| 本机环境编排 | 仅通过回环地址连接 BitBrowser Local API，读取、筛选、打开、关闭和排列已有环境，不修改环境的指纹或代理配置。 |
| 录制与可视化工作台 | 通过 Playwright 和 CDP 录制真实页面操作，并在直线或图模式工作流中编辑定位器、值、目标、分支、循环和人工接管节点。 |
| 强制执行门禁 | 批量执行前必须完成无操作副作用的 dry-resolve，并获得与当前内容一致的单环境 dry-run 批准。 |
| 按环境分配数据与密钥 | 导入 Excel 或 CSV 变量行，支持变量、密钥、上一步输出和手动输入，并对保存的密钥进行加密。 |
| 批量失败隔离 | 通过环境锁和 Worker 槽位调度任务，单个环境失败不会阻断无关环境；同时提供并发建议和窗口自动排列。 |
| 证据与恢复 | 采集脱敏网络证据，并保存结构化报告、日志、截图、运行记录、检查点和脱敏调试导出，用于诊断和受控续跑。 |

## 快速开始

### 使用要求

- 安装并启动 BitBrowser 桌面客户端。
- 启用 BitBrowser Local API。
- 使用 Windows x64、Windows ARM64 或 Apple Silicon 芯片的 macOS。

### 下载与安装

从[最新发布页](https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest)下载安装包。

| 平台 | 发布文件 | 安装方式 |
| --- | --- | --- |
| Windows x64 | 文件名以 `_x64-setup.exe` 结尾 | 运行对应的 NSIS 安装程序。 |
| Windows ARM64 | 文件名以 `_arm64-setup.exe` 结尾 | 运行对应的 NSIS 安装程序。 |
| macOS Apple Silicon | 文件名以 `_aarch64.dmg` 结尾 | 打开 DMG，将 **BBT Automator** 拖入「应用程序」。 |

当前 macOS 发布版本使用 ad-hoc 签名且未经 Apple 公证。如果首次打开被 Gatekeeper 拦截，请先尝试打开应用，再前往「系统设置 → 隐私与安全性」，点击「仍要打开」。

如果确认安装包下载自官方发布页，也可以只移除该应用的隔离属性：

```bash
xattr -dr com.apple.quarantine "/Applications/BBT Automator.app"
```

如果 macOS 提示权限不足，请运行：

```bash
sudo xattr -dr com.apple.quarantine "/Applications/BBT Automator.app"
```

该命令只移除 **BBT Automator** 的隔离属性，不会修复已损坏的应用，也不能替代对安装包官方来源的核验。

当前发布矩阵不生成 Intel macOS 或 Linux 安装包。BBT Automator 配合 BitBrowser 已有环境工作，不替代 BitBrowser 客户端。

## 使用方法

### 连接并选择环境

打开「BitBrowser 环境」，连接本机客户端，刷新环境列表，再按分组、状态或搜索条件缩小目标范围。默认端点是 `http://127.0.0.1:54345`。

### 录制并编辑工作流

新建工作流，选择一个测试环境，录制浏览器操作并检查生成的步骤。工作台支持普通页面、标签页、插件页面或弹窗、数据提取、截图、页面上下文 HTTP 请求、图分支、循环和人工接管。

### 通过执行门禁

运行「验证样本」，执行不会产生点击、填写、选择、上传或提交副作用的 dry-resolve。失败报告会阻断执行；警告报告需要人工明确确认后才能进入单环境 dry-run；批量执行则要求 dry-run 批准与当前工作流哈希及变量集内容一致。

### 批量运行并检查证据

选择运行环境和并发数，再启动已批准的工作流。每个环境的结果相互隔离。通过运行日志、校验报告、截图和检查点定位失败，并判断续跑是否安全。

## 配置

运行时设置保存在操作系统的应用数据目录中，并通过应用界面编辑。

| 设置 | 用途 | 默认值 |
| --- | --- | --- |
| BitBrowser Local API 主机 | 将服务访问限制在本机 | `127.0.0.1` |
| BitBrowser Local API 端口 | 指定本机 BitBrowser 服务端口 | `54345` |
| 界面语言 | 选择英文或简体中文界面 | `en-US` |
| 主题 | 选择浅色或深色工作区 | `light` |
| 窗口自动排列 | 在打开、关闭和批量运行环境时排列 BitBrowser 窗口 | `on` |
| 批量打开模式 | 使用 BitBrowser 队列控制环境启动节奏 | `safe` |
| 批量打开并发 | 自动计算适合当前设备的启动并发，或使用显式数值 | `auto` |
| 更新模式 | 由用户明确触发更新检查 | `manual` |
| 关闭行为 | 关闭时询问退出应用还是继续保留 | `ask` |

## 更新与发布说明

更新检查默认为手动触发。打包版本可以读取本仓库中带签名的更新清单，也可以在应用设置中启用启动时自动检查。

- [最新安装包](https://github.com/lwx25799/bitbrowser-tool-releases/releases/latest)
- [全部版本与更新日志](https://github.com/lwx25799/bitbrowser-tool-releases/releases)

## 本地数据与安全

- BBT Automator 仅通过回环地址上的 Local API 与 BitBrowser 通信。
- 工作流、批准、运行记录、设置和证据保存在本机应用数据目录中。
- 保存的密钥会加密存储，仅在确实需要明文的最小执行边界解密。
- 脱敏调试导出在写入前会经过敏感内容扫描，发现风险时拒绝落盘。

## 许可证

BBT Automator 采用 **BBT Automator Source Available License**。本软件采用源码可用许可，不属于开源软件；商业使用需要另行协商商业许可证。随源代码分发的法律文本当前为 Version 1.0 律师审阅草案。

---

<p align="center">
  BitBrowser 归其权利人所有，与 BBT Automator 无关联。
</p>
