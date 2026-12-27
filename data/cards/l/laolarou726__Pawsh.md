# laolarou726/Pawsh

⭐ 70 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**跨平台 GPU 加速终端与一体化远程工作台**

用 Rust + GPUI 构建的 GPU 加速终端模拟器与纯 Rust SSH 客户端，覆盖 macOS/Windows/Linux。核心终端之上提供 31 个可热开关的内置插件：SSH/SFTP/Mosh/串口/Docker/K8s/tmux 连接管理、分屏、命令面板、IntelliSense 补全、会话录制、主题系统、双语 UI 与 WASM/Lua 第三方插件。凭据存于系统钥匙串。可选 AI 助手默认关闭，需自带 API key 或本地 Ollama，不自动执行命令。提供包管理器安装、预编译包与源码编译途径。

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

- 31 个可随时开关的内置插件，含 SSH/SFTP/Mosh/Docker/K8s/tmux 连接
- 可选 AI 助手默认关闭，支持自带 API key 或本地 Ollama
- 凭据仅存系统钥匙串，云同步本地加密后上传
- 支持 WASM/Lua 第三方插件与中英双语界面

## 适用场景

- 统一管理 SSH、容器与串口等远程连接
- 用 AI 助手辅助命令输入（自带 key 或 Ollama）
- 录制并回放终端会话，自动脱敏敏感信息
- 跨设备加密同步配置与凭据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A fast, GPU-accelerated terminal and all-in-one remote workspace for macOS, Windows, and Linux.
> L39: Press `Cmd+K` *(macOS)* or `Ctrl+Shift+K` *(Windows / Linux)* to jump anywhere instantly — connect to saved servers
> L73: All **31 built-in plugins** can be turned on or off live in **Preferences → Plugins** (the AI Assistant is **off by

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 69
    line [21, 41, 52, 61, 65]
```

2026-12-23 21 → 2026-12-27 65（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `35c9b61c3563` · [字段定义](../../DATASET.md)*
