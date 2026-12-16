# spearsheep/anima-brain

⭐ 96 · HTML · MIT · 推送 2026-11-30 · [GitHub](https://github.com/spearsheep/anima-brain) · [官网](https://anima-lab.io) · 个人维护 · 中文 README

**为 AI 陪伴类 Agent 提供本地持久记忆与情感连续性的 Python SDK**

开发者工具包，将 Anima Lab 的记忆与脑架构改编为独立 Python 实现：提供基于证据的记忆（原文消息、来源事实、修正与关联证据）、本地 SQLite+FTS5 检索、可选嵌入、语义/情景摘要与角色人格设定。引擎本地运行、无头化，不依赖 Anima 账号或 Convex 后端；通过环境变量接入任意 Chat Completions 兼容模型。提供 MCP 集成、CLI、可选 React 版 Companion Studio 示例界面。语音通话与动画视频依赖单独配置的外部服务商。Alpha 阶段，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 SQLite+FTS5 存储，无需 Anima 账号或 Convex 后端
- 来源背书的记忆：原文、事实、修正、上下文笔记与关联证据
- 通过 MCP 暴露记忆控制工具，支持 Claude Code、Claude Desktop、DeepSeek Harness 等宿主
- 流式语音通话与可选动画视频通话适配器

## 适用场景

- 为自己的陪伴类 Agent 接入持久记忆与角色人格
- 通过 MCP 让 Claude Desktop 等宿主获得记忆工具
- 本地单机运行角色聊天与记忆检视示例界面

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: A developer toolkit for building agents with **persistent memory, character identity
> L43: The engine runs locally with SQLite + FTS5. It requires no Anima account or Convex
> L175: For Claude Code, Claude Desktop and DeepSeek Harness:

## 星数曲线

```mermaid
xychart-beta
    title "spearsheep/anima-brain 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 48 --> 100
    line [52, 69, 76, 79, 82, 85, 86, 87, 88, 89, 90, 91, 93, 92, 94, 95, 96, 96]
```

2026-11-17 52 → 2026-12-16 96（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `568250d17bf3` · [字段定义](../../DATASET.md)*
