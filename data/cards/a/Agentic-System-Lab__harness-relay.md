# Agentic-System-Lab/harness-relay

⭐ 52 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**本地任务助手：编排多个编程 Agent CLI 协作处理代码与问题**

运行于本地（SQLite + 127.0.0.1 服务）的任务助手，将 Claude Code、Codex、Grok、Cursor、Copilot 等 7 个商业 CLI 与 OpenCode、Goose、Cline 等 5 个开源编程 Agent 组成团队。lead agent 按问题从模板挑选或设计团队，确认后各成员以 roundtable、parallel 或 relay 模式协作，输出流式汇入单一会话。提供 git worktree 隔离编辑、权限审批、自动化触发、自带浏览器/邮件/日历工具与桌面预览发布到 Render/Neon。要求 Node.js 24.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个编程 Agent CLI 混编一个团队，lead agent 按问题自动组队
- roundtable/parallel/relay 协作模式与 @mentions 点名
- 每工作目录 git 仓库化、worktree 隔离与 diff 展示
- 自动化：定时、邮件/PR/CI 事件与 webhook 触发，可跨天追踪目标

## 适用场景

- 让多个编程 Agent 并行修同一个 bug 后择优采纳
- 把客户访谈、财报对账等文档交给 Agent 团队接力处理
- 定时或事件驱动的自动化审查与提醒任务
- 用自建 vLLM/兼容服务器上的模型运行开源 Agent

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: A local task assistant: the real **Claude Code, Codex, Grok, Cursor, Antigravity, Copilot and Muse Code** CLIs, and
> L15: For each question, a lead agent picks the team from your templates (or adapts one, or designs a new one); the team 

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 23 --> 54
    line [25, 27, 31, 33, 35, 38, 41, 42, 43, 47, 48, 52, 52]
```

2026-11-12 25 → 2026-12-04 52（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `c035e296251e` · [字段定义](../../DATASET.md)*
