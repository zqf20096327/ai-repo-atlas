# Agentic-System-Lab/harness-relay

⭐ 69 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 个人维护

**本地任务助手：编排 12 种编码 agent CLI 组队协作**

一个运行在本机的任务助手应用，将用户已有的编码 agent CLI（Claude Code、Codex、Grok、Cursor、Antigravity、Copilot、Muse Code 及 OpenCode、Goose 等 5 个开源 agent）组成团队，由 lead agent 为每个问题挑选或设计团队与轮次规则；以用户自己的登录与 API key 运行各 CLI，将消息流转给各成员并汇入单一聊天流。支持 roundtable/parallel/relay 对话模式、git worktree 隔离编辑、权限与审批、定时/事件自动化、自带浏览器/邮件/日历工具、会议转写与云端发布。提供 macOS/Windows/Linux 桌面应用及 GitHub Codespaces 免安装试用。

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

- lead agent 按问题自动挑选/设计 agent 团队（角色、模型、轮次顺序）
- 12 种编码 agent CLI 混编于一队，使用用户自己的登录与工具
- parallel 模式下每个 agent 在独立 git worktree 工作，diff 呈现改动
- 自动化支持定时、事件（邮件/PR/CI 失败/文件）与 webhook 触发

## 适用场景

- 让多个 agent 并行修同一个 bug，比较各方案 diff 后择一采用
- 把客户访谈、财报对账、竞品页面等材料交给 agent 团队接力处理成文档
- 设定自动化在每天固定时间或事件发生时驱动 agent 团队执行任务

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: A local task assistant: the real **Claude Code, Codex, Grok, Cursor, Antigravity, Copilot and Muse Code** CLIs, and
> L15: For each question, a lead agent picks the team from your templates (or adapts one, or designs a new one); the team 

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 30 --> 72
    line [33, 35, 38, 41, 42, 43, 47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 69]
```

2026-11-18 33 → 2026-12-17 69（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e067d47e26c5` · [字段定义](../../DATASET.md)*
