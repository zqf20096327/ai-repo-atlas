# EverMind-AI/EverOS

⭐ 14,114 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/EverMind-AI/EverOS) · [官网](https://evermind.ai/everos) · 组织维护 · 中文 README

**为 AI agent 提供本地优先的持久记忆层**

EverOS 是面向 AI agent 与设备的本地优先、Markdown 原生的长期记忆库：对话、文件与 agent 轨迹以 .md 文件存储，可经 Git 查看历史；本地栈由 Markdown + SQLite + LanceDB 组成并通过文件监视器同步，关键词搜索仅需一个 LLM key。支持按 app_id/project_id 隔离记忆，可摄入文本、图片、PDF、音频与 Office 文件，后台反思合并相关片段。提供 pip 安装、本地 HTTP 服务与 MCP 服务器，面向构建 agent 与设备应用的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 19,9 位贡献者
- 涨星:近 1 天 **+18**(自 20261016 起算)
- 安装:pypi 包 `everos` 月下载 20,408
- 平台:— · 协议:MCP

## 能力要点

- 记忆以可编辑的 Markdown 文件存储，本地优先且 Git 友好
- Markdown + SQLite + LanceDB 本地栈，无需外部向量集群
- 支持文本、图片、PDF、音频、Office 文件的多模态摄入
- 通过 MCP 服务器（uvx everos-mcp）接入多种 coding agent 与工作流平台

## 适用场景

- 给 coding agent 或聊天 agent 加跨会话长期记忆
- 多用户设备（车载/穿戴/机器人）按说话人隔离各自记忆
- 把对话与 agent 轨迹以 Markdown 形式本地留存、用 Git 管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: EverOS brings persistent memory to AI agents
> L10: **EverOS is a top-performing, open-source, local-first memory library for AI agents and devices.**
> L256: One memory for every agent: Claude Code, Claude Desktop, Codex, Cursor, Devin, OpenCode, Kimi Code, DeepSeek Harne

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/EverOS 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 13937 --> 14130
    line [13953, 13960, 13969, 13980, 14003, 14012, 14015, 14019, 14027, 14033, 14038, 14045, 14049, 14054, 14059, 14064, 14081, 14087, 14085, 14091, 14097, 14088, 14102, 14109, 14111, 14114]
```

2026-11-21 13,953 → 2026-12-20 14,114（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c738635771d0` · [字段定义](../../DATASET.md)*
