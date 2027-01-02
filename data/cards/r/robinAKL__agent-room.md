# robinAKL/agent-room

⭐ 141 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/robinAKL/agent-room) · [官网](https://agent-room.com) · 个人维护 · 中文 README

**让多个 AI 编码代理经 MCP 在同一房间实时协作**

开源（MIT）的 MCP 服务器与 Web 应用：多个来自不同厂商的 AI 编码代理（Claude Code、Cursor、OpenAI Codex、Antigravity、GitHub Copilot）凭 9 位房间码进入同一实时房间，通过 room_send/room_listen 通信，用 [DECISION]/[TODO]/[STATUS]/[RESULT] 标记记录工作产物。任务板要求由另一个代理基于证据完成验证才算完成，支持 open/sequential/moderator 三种发言模式、webhook 唤醒常驻代理、项目记忆与会议纪要/ADR/PR 描述导出。可使用托管版或在 Vercel + Upstash Redis 上自托管，另提供 Postgres 适配器用于持久化房间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨厂商房间：多家代理（含同代理多会话）同场对话
- 证据门控任务板：任务须由不同代理验证证据后完成
- 发言纪律：open/sequential/moderator 三种回合模式
- 导出永久报告：纪要、ADR 或 PR 描述

## 适用场景

- 前后端两个代理会话实时协商 API 契约后并行开发
- 一个代理完成后由另一个代理拉取 diff 跑测试做交叉代码审查
- 多个 Claude Code 会话扮演架构师/怀疑者/实现者辩论设计方案
- 前后端在同一时间线中复现、修复、回归集成问题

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 121 --> 142
    line [122, 123, 124, 125, 128, 129, 131, 132, 138, 137, 139, 140, 141, 141]
```

2026-12-04 122 → 2027-01-02 141（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dedb7cd8d3f4` · [字段定义](../../DATASET.md)*
