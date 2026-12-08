# Agentic-System-Lab/harness-relay

⭐ 53 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**给开发者的本地任务助手：编排 12 个编码 agent 协作**

一个本地运行的任务助手桌面应用（macOS/Windows/Linux，手机浏览器可开），把用户已安装的编码 agent CLI（Claude Code、Codex、Grok、Cursor、Antigravity、Copilot、Muse Code 及 OpenCode、Goose、Cline、OpenHands、Pi 五个开源 agent）组成团队。主 agent 按问题从模板挑选或设计团队；支持 roundtable/parallel/relay 对话模式、@mentions、git worktree 隔离编辑、每聊天权限分级、自动化触发（定时/事件/webhook）、项目拆分子任务、自有浏览器与邮件/日历工具（经一个 MCP server）、以及 Render/Neon 一键云发布。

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

- 支持 12 个编码 agent CLI 混编一个团队，使用各自的登录、工具与会话
- 主 agent 为每个问题挑选或设计团队（角色、模型、轮次顺序）
- parallel 模式下各 agent 在独立 git worktree 工作，回复展示文件 diff
- 支持定时/事件/webhook 触发的自动化与跨天目标跟踪

## 适用场景

- 让多个 agent 并行修复同一个 bug 再挑选最佳 diff
- 把客户访谈附件转成 PRD 或把银行对账单与现金账做三路核对
- 为监控告警 webhook 自动开聊天并定位原因
- 用自建 vLLM 上的模型跑合同审阅流程

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: Harness Relay in 83 seconds: a task assistant whose members are the AI CLIs you use. The lead agent designs a team 
> L15: For each question, a lead agent picks the team from your templates (or adapts one, or designs a new one); the team 
> L38: - **Twelve coding agents, one task assistant**: the CLIs you already have, with their own tools, sessions and sign-

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 14 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-08"]
    y-axis "stars" 23 --> 55
    line [25, 27, 31, 33, 35, 38, 41, 42, 43, 47, 48, 52, 53, 53]
```

2026-11-12 25 → 2026-12-08 53（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `53e84b686389` · [字段定义](../../DATASET.md)*
