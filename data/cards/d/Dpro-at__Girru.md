# Dpro-at/Girru

⭐ 1,481 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Dpro-at/Girru) · [官网](https://girru.dev) · 个人维护

**面向个人与团队的本地优先 AI agent 工作区，统一管理多智能体与项目记忆**

Girru 是一个开源桌面工作区（macOS/Windows/Linux），将多个 AI agent、项目、工具与已连接的计算机组织在同一环境中：可创建带专长与权限的 agent、按部门分工、在共享对话中协作；核心机制是本地项目记忆系统，用本地嵌入模型 qwen3-embedding:0.6b 做混合检索，支持版本化、审批制更新与跨编码工具共享（AGENTS.md/MCP）。连接方式包括现有订阅（Claude Code、Codex、Google Antigravity）、API 与本地模型；Android/iOS 尚在路线图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地记忆检索：100 万条记忆 36 ms（Mac），混合检索支持英/阿/德语
- 记忆按项目/人物/任务组织，版本化更新、删除进 Trash 可恢复
- 通过 AGENTS.md 与 MCP 记忆服务器共享给 Claude Code、Codex、Cursor、Copilot
- 夜间空闲时段自动整理项目变更并生成晨报，新事实需人工审批

## 适用场景

- 让多个专长不同的 agent 分部门协作完成同一个项目
- 在 Claude Code、Cursor 等编码工具间共享同一份项目知识
- 在本地硬件上运行模型，保持工作流数据不出本机
- 通过 Telegram/WhatsApp/Discord/Slack 等渠道接入 agent

## 场景标签

`多智能体` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Girru is an open-source workspace that brings your AI agents, projects, tools, and connected computers into one pla
> L55: Create agents with different specialties, personalities, tools, and preferred models. Organise them into department
> L97: > - ⚡ **1 million memories searched in 36 ms** on your own computer, with the local model `qwen3-embedding:0.6b` — 

## 星数曲线

```mermaid
xychart-beta
    title "Dpro-at/Girru 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 1634
    line [71, 77, 78, 79, 92, 100, 107, 108, 110, 112, 113, 114, 115, 119, 120, 122, 124, 943, 1491, 1492, 1481, 1481]
```

2026-11-08 71 → 2026-12-08 1,481（+1,410）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `465e8937a2b9` · [字段定义](../../DATASET.md)*
