# runloopai/rl-cli

⭐ 15 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/runloopai/rl-cli) · [官网](https://runloop.ai) · 组织维护

**Runloop.ai 平台的 TUI+CLI 工具，管理 devbox 并集成 MCP**

面向 Runloop.ai 平台的命令行工具，提供两种形态：交互式 TUI（菜单、表格、实时更新）与传统 CLI（文本/JSON/YAML 输出，用于脚本自动化）。功能覆盖 devbox 创建与命令执行（PTY shell、日志查看）、快照、蓝图、对象存储、网络策略、密钥、网关配置与 MCP 配置管理。内置 MCP 服务器，可将 devbox 操作暴露给 Claude Desktop 等 AI 助手，支持 stdio 与 HTTP 两种启动模式。SSH 访问已退役，改用 `rli devbox pty`。需 Runloop API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 与 CLI 双模式，CLI 支持 text/JSON/YAML 输出
- MCP 服务器支持 stdio 与 HTTP 模式，可对接 Claude Desktop
- 管理 devbox、快照、蓝图、对象、网络策略、密钥等资源
- 支持自定义 API 端点（RUNLOOP_BASE_URL）

## 适用场景

- 在终端交互式管理 Runloop devbox 与快照
- 用脚本自动化批量创建/删除 devbox
- 让 Claude Desktop 直接操作我的 devbox

## 场景标签

 · 领域:开发工具/云平台 CLI

## 证据(README 行号)

> L7: A **TUI + CLI** for the Runloop.ai platform. Use it as an **interactive TUI** (Terminal User Interface) with rich UI
> L29: - 🤖 **Model Context Protocol (MCP) server for AI integration**
> L193: Runloop includes a Model Context Protocol (MCP) server that allows AI assistants like Claude to interact with your

## 星数曲线

```mermaid
xychart-beta
    title "runloopai/rl-cli 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d50c9ee88fa0` · [字段定义](../../DATASET.md)*
