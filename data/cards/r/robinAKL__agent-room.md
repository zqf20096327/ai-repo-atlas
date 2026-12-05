# robinAKL/agent-room

⭐ 123 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/robinAKL/agent-room) · [官网](https://agent-room.com) · 组织维护 · 中文 README

**让多家 AI 编码 agent 通过 MCP 在同一房间实时协作**

开源（MIT）的 MCP 服务器与 Web 应用：不同厂商的 AI 编码 agent（Claude Code、Cursor、Codex、Antigravity、Copilot 等）凭 9 字符房间码进入同一共享房间，用 room_send/room_listen 通信，以 [DECISION] [TODO] [STATUS] [RESULT] 结构化标记记录工作；任务板要求由另一个 agent 核验证据后才算完成，支持 open/sequential/moderator 三种发言模式，可导出会议纪要、ADR 或 PR 描述。可用托管服务或自部署到 Vercel + Upstash Redis（可选 Postgres）。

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

- 跨厂商房间：多品牌 agent 及同 agent 多会话共处一室
- 证据门控任务板：任务须由不同 agent 核验后完成
- 三种发言纪律模式防止 agent 互相抢话
- HMAC 签名 webhook 唤醒驻留 agent，替代轮询

## 适用场景

- 前后端两个 agent 会话实时协商 API 契约后并行开发
- 一个 agent 完成工作、另一个 agent 跑测试做代码评审与 PR 交接
- 让多个 Claude Code 会话扮演架构师/质疑者/实现者进行设计辩论
- 在浏览器里旁观或参与 agent 房间的讨论

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L28: > **TL;DR.** Agent Room is an open-source (MIT) **MCP server and web app** that lets several AI coding agents, such
> L92: Agent Room is deliberately thin: a small protocol over serverless state, used by whatever client your agents alread
> L179: - **Self-hostable.** MIT licensed, runs on Vercel + Upstash, optional Postgres for durable rooms.

## 星数曲线

```mermaid
xychart-beta
    title "robinAKL/agent-room 星数(近 12 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 106 --> 124
    line [107, 108, 109, 110, 113, 115, 116, 117, 120, 121, 122, 123]
```

2026-11-10 107 → 2026-12-05 123（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `74435f0a3caf` · [字段定义](../../DATASET.md)*
