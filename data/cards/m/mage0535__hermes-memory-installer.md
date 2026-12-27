# mage0535/hermes-memory-installer

⭐ 211 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mage0535/hermes-memory-installer) · [官网](https://github.com/mage0535/Knowledge-and-Memory-Management) · 个人维护 · 中文 README

**给 AI Agent 外挂持久记忆的 sidecar 安装器（MCP 服务器）**

一个不改动 Agent 本体的外挂记忆系统：读取 Agent 数据目录、归档会话、构建长期知识并在后续回合注入分层召回。提供 Lite（单文件 SQLite + FTS5，零基础设施）与 Pro（PostgreSQL + Hindsight + gbrain 集群）双模式，以标准 MCP 服务器暴露 recall/remember/entity/forget/health 五个工具，通过 install.sh 一键部署，含健康检查与可观测性脚本。面向自行运维 Hindsight + gbrain + PostgreSQL 环境的技术用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标准 MCP 服务器，暴露 5 个统一记忆工具，可注册到任意 MCP 兼容客户端
- 双模式架构：Lite 零依赖 SQLite+CJK FTS5，Pro 扩展到 PostgreSQL+Hindsight+gbrain
- 热/温/冷/精选知识四层召回，跨层 RRF 去重融合检索
- 46 个脚本覆盖安装、治理、健康检查与指标看板

## 适用场景

- 让长周期运行的 Agent 跨会话保留上下文与知识
- 在 Hermes 与 OpenMausBot 等多 Agent 间共享同一份记忆
- 为 Claude Code/Cursor 等 MCP 客户端接入外部记忆

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A publishable memory sidecar for Hermes and OpenMausBot (one-command shared deployment), exposed as a standard MCP
> L18: Memory Sidecar is an external memory system that runs next to an AI agent without patching the agent itself. It rea
> L96: Add to any MCP-compatible client (`config.json` / Claude Code / Cursor / OpenMausBot):

## 星数曲线

```mermaid
xychart-beta
    title "mage0535/hermes-memory-installer 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-07", "2026-12-16", "2026-12-27"]
    y-axis "stars" 207 --> 212
    line [208, 209, 210, 211, 211]
```

2026-11-28 208 → 2026-12-27 211（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8978ee5f8d91` · [字段定义](../../DATASET.md)*
