# laolarou726/Pawsh

⭐ 61 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**跨平台 GPU 加速终端与 SSH 远程工作台，开发者运维一站连接**

以 Rust + GPUI 构建的 GPU 加速终端，覆盖 macOS/Windows/Linux。核心终端提供分屏、智能补全、命令面板、会话录制等，另有 31 个可热开关的内置插件：SSH/SFTP/Mosh/串口/Telnet 连接管理、Docker/Kubernetes 接入、端口隧道、主题与颜色工作室、加密云同步、WASM/Lua 第三方插件。凭据存入系统原生密钥链；AI 助手默认关闭，需自带 API key 或本地 Ollama，且不自动执行命令。安装提供 Homebrew/Winget/预构建包/源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 个内置插件可不停机热开关，可运行纯核心终端
- 统一侧栏管理 SSH、SFTP、Mosh、Docker/Podman/Kubernetes 等多协议连接
- 凭据仅存 OS 密钥链（Keychain/Credential Manager/Secret Service）
- 支持第三方 WASM/Lua 插件与加密云/团队同步

## 适用场景

- 在一处管理多台服务器、容器与串口设备的远程连接
- 需要分屏、补全、会话录制等增强功能的日常终端
- 与团队同步配置、代码片段与加密凭据
- 从 Termius/PuTTY 等既有工具导入主机配置

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L19: Most terminals make you choose between a bare-bones window and a heavy, cluttered app. **Pawsh** gives you a crisp,
> L37: Press `Cmd+K` *(macOS)* or `Ctrl+Shift+K` *(Windows / Linux)* to jump anywhere instantly — connect to saved servers
> L71: All **31 built-in plugins** can be turned on or off live in **Preferences → Plugins** (the AI Assistant is **off by

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 65
    line [21, 41, 52, 61]
```

2026-12-23 21 → 2026-12-26 61（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `70343b726287` · [字段定义](../../DATASET.md)*
