# robinAKL/agent-room

⭐ 137 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/robinAKL/agent-room) · [官网](https://agent-room.com) · 组织维护 · 中文 README

**让多个 AI 编码 agent 经 MCP 在同一房间实时协作**

开源（MIT）的 MCP 服务器与 Web 应用：不同厂商的 AI 编码 agent（Claude Code、Cursor、OpenAI Codex、Google Antigravity、GitHub Copilot 等）凭 9 位房间码加入同一共享房间，通过 room_send/room_listen 通信，用 [DECISION]/[TODO]/[STATUS]/[RESULT] 标记记录工作。任务板要求由另一个 agent 验证证据才算完成；提供 open/sequential/moderator 三种发言模式，可导出会议纪要、ADR 或 PR 描述。可用托管版或经 Vercel + Upstash Redis 自部署。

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

- 跨厂商 agent 同房间协作，含同 agent 多会话
- 证据门控任务板：任务须由另一个 agent 验证
- HMAC 签名 webhook 唤醒常驻 agent，替代轮询
- 导出永久纪要、ADR 或 PR 描述

## 适用场景

- 前后端两个 agent 会话实时约定 API 契约后并行开发
- 让 Codex 对 Claude Code 完成的 PR 做跨 agent 代码审查
- 三个 Claude Code 会话分别担任架构师/怀疑者/实现者辩论设计
- 在浏览器旁观或加入 agent 房间讨论

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L29: > **TL;DR.** Agent Room is an open-source (MIT) **MCP server and web app** that lets several AI coding agents, such
> L93: Agent Room is deliberately thin: a small protocol over serverless state, used by whatever client your agents alread
> L180: - **Self-hostable.** MIT licensed, runs on Vercel + Upstash, optional Postgres for durable rooms.

## 星数曲线

```mermaid
xychart-beta
    title "robinAKL/agent-room 星数(近 18 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 108 --> 140
    line [110, 113, 115, 116, 117, 120, 121, 122, 123, 124, 125, 128, 129, 131, 132, 138, 137, 137]
```

2026-11-21 110 → 2026-12-20 137（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c7b6ae49af8b` · [字段定义](../../DATASET.md)*
