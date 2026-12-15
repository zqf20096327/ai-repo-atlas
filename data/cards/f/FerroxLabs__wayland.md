# FerroxLabs/wayland

⭐ 622 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/FerroxLabs/wayland) · [官网](https://getwayland.com) · 组织维护

**本地优先的桌面 AI agent 指挥中心，统一驱动机器上的各 AI CLI**

Wayland 是一个 local-first 的桌面 AI agent 应用（Rust 引擎 + Electron 桌面端），既可独立执行任务，也可从单一界面驱动 Claude Code、Codex、Gemini、Qwen、Goose 等 CLI agent。提供文件读写/Shell 等内置工具、跨 agent 共享的 SQLite 记忆（五个分区）、多 agent 团队协作、177 个工作流、定时任务与 Mission Control 监控面板。支持 MCP 协议接入外部服务，自托管走 npm 包，桌面端提供多平台安装包，许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一指挥中心驱动 Claude Code、Codex、Gemini、Qwen、Goose 等多个 AI CLI
- 跨会话持久记忆：五个 SQLite 分区（工作/情景/语义/程序/用户画像）
- 自然语言组建多 agent 团队，在共享 blackboard 上协作
- 支持通过 stdio/SSE/streamable-HTTP 添加任意 MCP server

## 适用场景

- 在一个界面里统一管理我已订阅的多个 AI CLI 工具
- 把跨数周的项目文件、对话和记忆放在一处持续推进
- 用定时任务让 agent 在我离开时自动完成周期性工作
- 在 VPS 上自托管一个随时在线、手机可访问的 agent

## 场景标签

`多智能体` `工作流自动化` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Wayland is a local-first desktop AI agent that runs on your machine and drives Claude Code, Codex, Gemini, Qwen, Go
> L26: Wayland is the command center for every AI CLI on your machine. It is a full agent in its own right, and it also dr
> L123: Drive Claude Code, Codex, Gemini, Qwen, Goose and a dozen more from a single command center, on your own keys, nev

## 星数曲线

```mermaid
xychart-beta
    title "FerroxLabs/wayland 星数(近 10 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 616 --> 623
    line [618, 617, 618, 619, 618, 619, 620, 621, 622, 622]
```

2026-11-16 618 → 2026-12-15 622（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `da1b181ee50b` · [字段定义](../../DATASET.md)*
