# laolarou726/Pawsh

⭐ 52 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**跨平台 GPU 加速终端与远程工作台，开发者用**

用 Rust + GPUI 构建的 GPU 加速终端，覆盖 macOS/Windows/Linux，核心终端之外提供 31 个可热开关的模块化插件：SSH/SFTP/Mosh/Serial/Docker/K8s 连接、分屏、命令面板、IntelliSense 补全、会话录制、主题与加密云同步等。凭据存于系统钥匙串，AI 助手默认关闭、需自带 API key 或本地 Ollama 且不自动执行命令。安装支持 Homebrew/Winget 预编译包，也可从源码 cargo 构建。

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

- 31 个内置插件可运行时开关，支持 WASM/Lua 第三方插件
- 多协议连接统一侧栏：SSH、SFTP、Docker/K8s、Mosh、串口、tmux
- 凭据仅存系统钥匙串（Keychain/Credential Manager/Secret Service）
- 可选 BYOK AI 助手，默认关闭，支持本地 Ollama

## 适用场景

- 在一处管理 SSH 主机、容器与串口连接并用 SFTP 传文件
- 远程服务器运维时用 PROD/STAGING 标记与危险命令警告防误操作
- 录制并回放终端会话且自动脱敏
- 中英文双语界面下自定义主题与字体链

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5:  A fast, GPU-accelerated terminal and all-in-one remote workspace for macOS, Windows, and Linux.
> L37: Press `Cmd+K` *(macOS)* or `Ctrl+Shift+K` *(Windows / Linux)* to jump anywhere instantly — connect to saved servers
> L71: All **31 built-in plugins** can be turned on or off live in **Preferences → Plugins** (the AI Assistant is **off by

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 55
    line [21, 41, 52]
```

2026-12-23 21 → 2026-12-25 52（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2d0dfe46f77d` · [字段定义](../../DATASET.md)*
