# laolarou726/Pawsh

⭐ 90 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**GPU 加速的跨平台终端与纯 Rust SSH 远程工作台**

基于 Rust 与 GPUI 0.3 构建的终端模拟器，覆盖 macOS、Windows、Linux。核心终端引擎支持两级 GPU 文本渲染、多 shell 自动集成、命令历史与模糊补全；通过 36 个可热开关的内置插件扩展 SSH、SFTP、RDP/VNC 远程桌面、Docker/Podman/Kubernetes 管理、Mosh、串口、tmux 等连接方式。内置可选的 BYOK AI 助手（默认关闭），支持多家模型与 Ollama 流式输出、审批门控的 Agent 模式与 MCP 客户端。全部依赖纯 Rust 供应链，无 OpenSSL/libssh2/CMake。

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

- 36 个可不停机热开关的模块化内置插件，可一键退化为纯核心终端
- 统一侧边栏管理 SSH/SFTP/RDP/VNC/Docker/K8s/Mosh/串口/tmux 连接
- 可选 BYOK AI 助手：流式输出、审批门控 Agent 模式、MCP 客户端
- FIDO2 硬件密钥、TOTP 自动填充、OS 钥匙链凭证存储等安全机制

## 适用场景

- 用单一工具统一管理 SSH 主机、容器与远程桌面会话
- 在终端中通过可配置的 AI 助手解释或生成命令
- 以插件开关定制轻量或全功能终端工作区
- 从 Termius/PuTTY 等六种客户端导入已有主机配置

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5:  A fast, GPU-accelerated terminal and all-in-one remote workspace for macOS, Windows, and Linux.
> L46: - **Optional BYOK AI Assistant 2.0 (`pawsh.ai`, off by default)** — Real-time pure-Rust SSE/NDJSON streaming across

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 96
    line [21, 41, 52, 61, 65, 70, 85, 90]
```

2026-12-23 21 → 2026-12-31 90（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b98951a4032a` · [字段定义](../../DATASET.md)*
