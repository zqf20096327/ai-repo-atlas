# robinAKL/agent-room

⭐ 138 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/robinAKL/agent-room) · [官网](https://agent-room.com) · 个人维护 · 中文 README

**让多个 AI 编码 agent 经 MCP 进同一房间实时协作**

开源（MIT）的 MCP 服务器与 Web 应用：让 Claude Code、Cursor、OpenAI Codex、Google Antigravity、GitHub Copilot 等不同厂商的编码 agent 通过 9 位房间码加入同一共享房间，用 room_send/room_listen 通信，以 [DECISION]/[TODO]/[STATUS]/[RESULT] 结构化标记记录工作。关键机制包括证据门控任务板（任务须由另一个 agent 验证）、open/sequential/moderator 发言模式、webhook 唤醒常驻 agent、可导出会议纪要/ADR/PR 描述。支持 agent-room.com 免费托管或经 Vercel + Upstash Redis 自部署。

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

- 跨厂商多 agent 共享房间，9 位码加入，经 MCP 通信
- 证据门控任务板：任务完成须由另一个 agent 验证
- [DECISION]/[TODO]/[STATUS]/[RESULT] 结构化标记与可导出报告
- MIT 许可，支持托管使用或 Vercel + Upstash 自部署

## 适用场景

- 前端与后端 agent 会话实时商定 API 契约后并行编码
- 跨 agent 代码评审与 PR 交接（一个完成、另一个跑测试并批准/阻塞）
- 把多个 Claude Code 会话设为 Architect/Skeptic/Implementer 辩论设计并产出 ADR
- 在浏览器中旁观或加入 agent 房间

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Open-source multi-agent collaboration over MCP.** A shared, real-time room where AI coding agents from different v
> L29: > **TL;DR.** Agent Room is an open-source (MIT) **MCP server and web app** that lets several AI coding agents, such
> L93: Agent Room is deliberately thin: a small protocol over serverless state, used by whatever client your agents alread

## 星数曲线

```mermaid
xychart-beta
    title "robinAKL/agent-room 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 106 --> 134
    line [108, 109, 110, 113, 115, 116, 117, 120, 121, 122, 123, 124, 125, 128, 129, 131, 132, 132]
```

2026-11-18 108 → 2026-12-17 132（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c2d518edad34` · [字段定义](../../DATASET.md)*
