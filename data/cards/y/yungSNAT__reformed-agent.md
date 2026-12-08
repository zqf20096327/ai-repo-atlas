# yungSNAT/reformed-agent

⭐ 364 · Rust · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/yungSNAT/reformed-agent) · 个人维护

**给开发者的无 Python/Node 依赖的 Rust 版命令行 Agent 运行时**

Hermes Agent 的 Rust 移植，以 Rust 二进制安装，命令行或聊天平台使用，声称与上游 NousResearch/hermes-agent 功能对齐，并继承 Hermes Agent Ultra 的可靠性、安全与运维控制层。提供单实例交互 TUI、一次性查询（--query/--query-file）、单次运行的轮数与费用上限（--max-turns/--max-cost）、费用上限触发的 fallback 模型切换、网关模式（cron 与 HTTP webhook、桌面端本地 socket 协议）、doctor 深度诊断、从 Hermes 主目录及 Claude Code/Codex 配置导入的迁移命令。上游源码安装器的 Python/Node/npm/pnpm/ripgrep/FFmpeg 不再需要，但调用外部程序的工具（如 FFmpeg、部分 MCP 服务器的 npx）仍需对应程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 二进制安装，无需 Python 或 Node.js 运行时
- 单次运行的 --max-turns 与 --max-cost 限制及 80% 费用时 fallback 模型切换
- 网关模式支持 cron 任务、HTTP webhook 与 Hermes Desktop 本地 socket 会话
- 从 Hermes 主目录、Claude Code、Codex 导入配置与迁移命令

## 适用场景

- 在无 Python/Node 环境的机器上运行命令行 Agent
- 为一次性 Agent 任务设置轮数和费用上限
- 将现有 Hermes Agent 或 Claude Code/Codex 的配置迁移到本工具
- 通过网关承载定时任务与 webhook

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Reformed Agent is a Rust port of Hermes Agent and a Rust-first autonomous agent runtime that you run from the comma
> L124: hermes-ultra chat --query "summarize this repository"
> L144: Gateway mode, in the foreground. Without chat platforms the gateway serves only cron jobs and HTTP webhooks; `herm

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 361
    line [6, 7, 8, 241, 298, 329, 329]
```

2026-11-25 6 → 2026-12-08 329（+323）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `7b5a7fc5fb77` · [字段定义](../../DATASET.md)*
