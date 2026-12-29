# Dataojitori/nocturne_memory

⭐ 1,458 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Dataojitori/nocturne_memory) · [官网](https://misaligned.top/memory) · 个人维护 · 中文 README

**面向 MCP Agent 的长期记忆服务器：跨会话/跨模型的持久化图状记忆**

以独立 MCP Server 形式运行，为 AI 客户端提供可回滚、可视化的长期记忆：记忆按 URI 层级组织为图状结构，支持 AI 自主增删改记忆（全 CRUD）、基于 disclosure 的条件触发召回、Aho-Corasick 关键词自动超链接，以及 system://boot 启动身份协议。提供浏览器 Dashboard 做记忆树浏览、diff 审计与一键回滚，每次 AI 写入自动生成版本快照，清理需人工确认。与任何支持 stdio/SSE 的 MCP 客户端配合使用，支持多人格命名空间隔离。自 v 起仅维护更新，新功能由 Horon 与 AISoulKeeper 承接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- URI 图路由记忆结构，别名支持多维关联网络
- AI 全 CRUD 自主写记忆，每次写入自动快照可回滚
- Disclosure 条件触发召回与 Aho-Corasick 自动超链接
- system://boot 启动身份协议与可视化 Dashboard 审计

## 适用场景

- 让 Claude Code / Cursor 等 MCP 客户端的 AI 跨会话保留记忆与人格
- 同时运行多个 AI 人格并隔离各自记忆空间
- 通过 Dashboard 审查、回滚 AI 对自身记忆的修改

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **In one line**: Let your AI remember who it is — across sessions, across models. An MCP-based long-term memory ser
> L39: Compatible with any MCP client (OpenClaw / Cursor / Windsurf / GitHub Copilot / Cline / OpenCode / Gemini CLI / Ope
> L99: Nocturne Memory stores memories in a standalone MCP Server, **bound to no LLM**.

## 星数曲线

```mermaid
xychart-beta
    title "Dataojitori/nocturne_memory 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1435 --> 1460
    line [1437, 1440, 1443, 1442, 1443, 1445, 1446, 1448, 1451, 1453, 1452, 1453, 1454, 1455, 1456, 1458, 1457, 1458, 1458]
```

2026-11-30 1,437 → 2026-12-29 1,458（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `1cbe53b4490f` · [字段定义](../../DATASET.md)*
