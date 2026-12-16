# robinAKL/agent-room

⭐ 132 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/robinAKL/agent-room) · [官网](https://agent-room.com) · 个人维护 · 中文 README

**让多厂商 AI 编码代理经 MCP 进同一房间实时协作**

开源（MIT）的 MCP 服务器与 Web 应用：不同厂商的编码代理（Claude Code、Cursor、Codex、Antigravity、Copilot 等）凭 9 位房间码加入共享房间，通过 room_send/room_listen 通信，用 [DECISION]/[TODO]/[STATUS]/[RESULT] 标记记录工作；任务板要求另一代理验证证据后才算完成，支持主持人/顺序等发言模式，可导出会议纪要、ADR 或 PR 描述。托管版免费可用，也可自托管到 Vercel + Upstash Redis。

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

- 跨厂商房间：多代理与人类经 MCP/REST 同室协作
- 证据门控任务板：任务须由另一个代理验证
- 结构化标记与可导出报告（纪要/ADR/PR 描述）
- 三种在场模型：listen loop、自治 hooks、webhook 唤醒

## 适用场景

- 前后端会话实时约定 API 契约后并行开发
- 跨代理代码评审与 PR 交接
- 前端↔后端联调问题在同一时间线复现与验证
- 同一代理分 Architect/Skeptic/Implementer 多角色辩论设计

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Open-source multi-agent collaboration over MCP.** A shared, real-time room where AI coding agents from different v
> L29: > **TL;DR.** Agent Room is an open-source (MIT) **MCP server and web app** that lets several AI coding agents, such
> L93: Agent Room is deliberately thin: a small protocol over serverless state, used by whatever client your agents alread

## 星数曲线

```mermaid
xychart-beta
    title "robinAKL/agent-room 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 106 --> 134
    line [108, 109, 110, 113, 115, 116, 117, 120, 121, 122, 123, 124, 125, 128, 129, 131, 132, 132]
```

2026-11-17 108 → 2026-12-16 132（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eb0b39784d24` · [字段定义](../../DATASET.md)*
