# RohiRIK/OpenLtm

⭐ 32 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/RohiRIK/OpenLtm) · 个人维护

**为 Claude Code 等编码 agent 提供本地长期记忆的 MCP 服务器/插件**

本地优先的长期记忆系统：通过 session hooks 在会话结束时保存决策、约定与踩坑记录，下个会话开始时自动注入相关记忆。混合检索由 SQLite FTS5 全文搜索加向量嵌入组成，用 Reciprocal Rank Fusion 融合，嵌入默认由本地 llama.cpp 服务器生成。数据存于单一本地 SQLite 文件，无云账号与遥测。记忆带衰减、supersede、过期标记与 janitor 机制；支持多个 agent 共享同一数据库、隐私脱敏与加密导出胶囊。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Session hooks 自动保存并注入跨会话记忆
- SQLite FTS5 + 向量嵌入的混合检索（RRF 融合）
- 记忆衰减、supersede 与 janitor 维护机制
- Claude Code、OpenCode、Pi、OpenClaw、Hermes 共享同一数据库

## 适用场景

- 让编码 agent 记住项目架构决策，避免每次会话重复解释
- 多个编码 agent 之间共享同一份项目记忆
- 在离线本地环境下运行 agent 记忆（嵌入本地生成）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: OpenLTM: local long-term memory MCP server and plugin for AI coding agents such as Claude Code, OpenCode, Pi, OpenCl
> L22: AI coding agents forget everything when a session ends or the context window compacts. OpenLTM gives them a **long-
> L93:  agent tools   ──▶ recall / learn / forget / context (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "RohiRIK/OpenLtm 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-10", "2026-12-12"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-13 30 → 2026-12-12 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3db74bcb2728` · [字段定义](../../DATASET.md)*
