# Agentic-System-Lab/harness-relay

⭐ 76 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**本地 AI 团队工作台：编排多款编码 agent CLI 协作**

一个本地桌面工作台，把 Claude Code、Codex、Grok、Antigravity、Copilot、Muse Code 等官方 CLI 与 OpenCode、Goose、Cline、OpenHands、Pi 等开源编码 agent 纳入同一界面，由 lead agent 按问题挑选或设计团队并分配角色与轮次。运行使用用户自己的登录与 API key，支持自定义 ACP 兼容 CLI 接入、git worktree 隔离编辑、权限审批、自动化任务、长期记忆与 token/费用统计。提供 macOS/Windows/Linux 桌面应用，也可通过 GitHub Codespaces 免安装试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 11 个编码 agent CLI 与自定义 ACP harness 于一个本地工作区
- lead agent 自动挑选/设计团队，支持轮询、并行、中继对话与 @mentions
- git worktree 隔离编辑、diff 展示、团队检查与分级权限审批
- 自带浏览器/邮件/日历 MCP 工具，外发消息经 outbox 审批

## 适用场景

- 把发布拆成多任务项目并让多个 agent 并行协作
- 在自建 vLLM 服务器上运行多 agent 做合同审查等工作
- 对比多个编码 agent 对同一问题的回答并分支追问
- 为调研、数据分析、营销等非代码场景组建 AI 团队

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Harness Relay in 83 seconds: a local AI team workspace built for AI-native users, powered by the AI CLIs you use. T
> L13: **Built for AI-native users.** A local workspace where the real **Claude Code, Codex, Grok, Antigravity, Copilot an
> L38: - **Eleven coding agents plus your own ACP harnesses, one local workspace**: the CLIs you already have, with their 

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 79
    line [41, 42, 43, 47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 70, 73, 74, 75, 76]
```

2026-11-25 41 → 2026-12-24 76（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5aee303b47fc` · [字段定义](../../DATASET.md)*
