# laolarou726/Pawsh

⭐ 41 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**跨平台 GPU 加速终端，为开发者整合远程工作区**

基于 Rust 与 GPUI 构建的跨平台终端应用，核心为 GPU 加速渲染终端，附带 31 个可独立开关的内置插件：SSH/SFTP/Mosh/Serial 等多协议连接、分屏、命令面板、智能补全、片段、会话录制、加密云同步、WASM/Lua 第三方插件等。AI 助手为可选插件且默认关闭，需自带 API key 或本地 Ollama，且不自动执行命令。提供三大平台预编译安装包，也可用 cargo 从源码构建；凭据存于系统原生密钥链。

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

- GPU 加速渲染，31 个内置插件可运行时热开关
- 多协议统一连接侧栏（SSH/SFTP/Docker/K8s/Mosh/Serial/Telnet/tmux）
- 可选 BYOK AI 助手，默认关闭，支持本地 Ollama，不自动执行命令
- 凭据仅存 OS 密钥链（Keychain/Credential Manager/Secret Service）

## 适用场景

- 在 macOS/Windows/Linux 上统一管理 SSH、容器与串口连接
- 需要分屏、补全、片段与录制回放的日常终端工作
- 团队通过加密同步共享设置、片段与凭据
- 偏好默认关闭 AI、自行接入 API 或本地模型的终端用户

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5:  A fast, GPU-accelerated terminal and all-in-one remote workspace for macOS, Windows, and Linux.
> L37: Press `Cmd+K` *(macOS)* or `Ctrl+Shift+K` *(Windows / Linux)* to jump anywhere instantly — connect to saved servers
> L71: All **31 built-in plugins** can be turned on or off live in **Preferences → Plugins** (the AI Assistant is **off by

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 43
    line [21, 41]
```

2026-12-23 21 → 2026-12-24 41（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9a352d42bd54` · [字段定义](../../DATASET.md)*
