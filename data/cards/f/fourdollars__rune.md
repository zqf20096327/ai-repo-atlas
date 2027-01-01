# fourdollars/rune

⭐ 15 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fourdollars/rune) · [官网](https://fourdollars.github.io/rune/) · 个人维护

**Rust 单二进制 AI Agent：CLI/TUI 助手、Markdown 协作与 CI 集成**

以 Rust 编写、编译为单一二进制的 AI Agent，提供五种运行模式：交互/管道 CLI、全屏 TUI 工作区、协作式 Markdown MCP 中心（Rune Notes，含内置 AI 聊天）、Vim/Neovim 补全服务器以及 Concourse CI 资源类型。安全机制为 5 层零信任沙箱（cgroups v2、网络命名空间、Seccomp BPF、Landlock、域白名单）与 allowlist/confirm/unrestricted 三种策略模式。支持多 LLM 提供方、11 个内置工具、Skills 与 stdio/HTTP MCP，可通过源码编译或 Docker 镜像运行，需 Linux 内核 5.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制支持 CLI、TUI、Notes、Vim 插件、Concourse CI 五种运行模式
- 5 层零信任沙箱（cgroups v2/netns/Seccomp BPF/Landlock/域白名单）
- 11 个内置工具与 Skills、stdio MCP 客户端、内置 Streamable HTTP MCP 服务器
- 多提供方 LLM 接入，含 GitHub Copilot 自动令牌刷新与 OpenRouter ZDR 过滤

## 适用场景

- 在终端以管道或交互方式调用 AI Agent 执行文件与命令类任务
- 为 Concourse CI 流水线接入 AI 资源类型
- 用 Rune Notes 搭建带 AI 聊天的协作 Markdown 中心
- 在 Vim/Neovim 中获得补全服务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A high-performance, zero-trust AI agent written in Rust. One single binary, multiple runtime modes: interactive/pipe
> L10: - **Multi-provider LLM support** — GitHub Copilot (auto token refresh), OpenRouter (with optional ZDR filtering), G

## 星数曲线

```mermaid
xychart-beta
    title "fourdollars/rune 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `80fec86c946f` · [字段定义](../../DATASET.md)*
