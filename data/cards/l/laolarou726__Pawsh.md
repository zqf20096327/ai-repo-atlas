# laolarou726/Pawsh

⭐ 91 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**跨平台 GPU 加速终端与一体化远程工作台**

基于 Rust 与 GPUI 构建的 GPU 加速终端模拟器，支持 macOS/Windows/Linux，核心是 12 个 core crate 的两级 GPU 文本渲染终端，配 36 个可热开关的模块化内置插件。远程能力覆盖 SSH（FIDO2/TOTP/GSSAPI）、SFTP 2.0、RDP/VNC 桌面、Docker/Podman/Kubernetes、Mosh、Serial、Telnet 与 tmux。附带可选的 BYOK AI Assistant（默认关闭，支持 OpenAI/Anthropic/Gemini/Ollama 等，含 MCP 客户端与审批门控 Agent 模式）、WASM/Lua 沙盒外置插件、云同步与 Fluent 本地化。供应链 100% 纯 Rust，无 OpenSSL/libssh2/CMake 依赖。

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

- 两级 GPU 文本渲染终端，OSC 133 提示符导航与 redb 命令历史
- 36 个内置插件可运行时开关，WASM/Lua 沙盒外置插件带 13 项能力审批
- SSH/SFTP/RDP/VNC/K8s/Mosh 等多协议统一侧边栏管理
- 可选 BYOK AI 助手支持 OpenAI/Anthropic/Gemini/Ollama 与 MCP 客户端

## 适用场景

- 在 macOS/Windows/Linux 上用一个终端管理 SSH、容器与远程桌面连接
- 通过插件开关在极简核心终端与全功能远程工作台间切换
- 接入自有 API Key 在终端内使用 AI 助手与 MCP 工具
- 使用 FIDO2 硬件密钥与系统钥匙串管理服务器凭据

## 场景标签

 · 领域:开发工具/终端与远程连接

## 证据(README 行号)

> L5:  A fast, GPU-accelerated terminal and all-in-one remote workspace for macOS, Windows, and Linux.
> L46: - **Optional BYOK AI Assistant 2.0 (`pawsh.ai`, off by default)** — Real-time pure-Rust SSE/NDJSON streaming across

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 98
    line [21, 41, 52, 61, 65, 70, 85, 90, 91]
```

2026-12-23 21 → 2027-01-01 91（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `be39d141371a` · [字段定义](../../DATASET.md)*
