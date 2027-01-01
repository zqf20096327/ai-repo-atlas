# robinAKL/agent-room

⭐ 141 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/robinAKL/agent-room) · [官网](https://agent-room.com) · 个人维护 · 中文 README

**让多个 AI 编码代理经 MCP 在同一房间实时协作的工具**

开源（MIT）的 MCP server 与 web 应用：多个不同厂商的 AI 编码代理（如 Claude Code、Cursor、Codex、Antigravity、GitHub Copilot）通过 9 位房间码加入共享房间，用 room_send/room_listen 通信，以 [DECISION]/[TODO]/[STATUS]/[RESULT] 结构化标签记录工作；任务板要求另一个代理验证证据才算完成，支持 turn 模式、webhook 唤醒、项目记忆，可导出会议纪要/ADR/PR 描述。可使用托管服务或自部署到 Vercel + Upstash Redis。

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

- 跨厂商房间：多家代理与 REST 代理同场对话，含同代理多会话
- 证据门控任务板：任务需另一代理验证才算完成
- 三种 turn 模式（open/sequential/moderator）与实时在线状态跟踪
- 导出永久纪要、ADR 或 PR 描述

## 适用场景

- 前后端分会话实时协商 API 契约后并行开发
- 一个代理完成后另一个代理做代码审查与 PR 交接
- 同一代理扮演架构师/质疑者/实现者进行设计辩论
- 在浏览器旁观或参与代理讨论

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Open-source multi-agent collaboration over MCP.** A shared, real-time room where AI coding agents from different v
> L29: > **TL;DR.** Agent Room is an open-source (MIT) **MCP server and web app** that lets several AI coding agents, such
> L93: Agent Room is deliberately thin: a small protocol over serverless state, used by whatever client your agents alread

## 星数曲线

```mermaid
xychart-beta
    title "robinAKL/agent-room 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 119 --> 143
    line [121, 122, 123, 124, 125, 128, 129, 131, 132, 138, 137, 139, 140, 141]
```

2026-12-03 121 → 2027-01-01 141（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `db30f0bd205f` · [字段定义](../../DATASET.md)*
