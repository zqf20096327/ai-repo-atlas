# aksika/abmind

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/aksika/abmind) · [官网](https://aksika.github.io/) · 个人维护

**给 AI agent 提供持久记忆与 RAG 检索的 Node.js 引擎**

基于 SQLite + FTS5 + embeddings 的 AI agent 持久记忆系统，提供四层召回（全文检索、三元组模糊匹配、语义嵌入、周期性汇总摘要）、夜间 sleep 维护流程（事实抽取、矛盾检测、记忆淘汰）、三级分辨率上下文组装、AES-256-GCM 加密的凭证保管、14 类注入检测与分级访问控制。以库、CLI、MCP server 及 agent hooks 四种形式交付，面向 7×24 运行的多语言 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层召回：FTS5 + trigram + embeddings + 汇总摘要，按相关性排序
- 夜间 sleep 维护：每周期 10-14 次 LLM 调用，自动整理与淘汰记忆
- trigram 模糊匹配支持日语/土耳其语/匈牙利语等黏着语
- 多种交付形态：Node.js 库、CLI、MCP server、agent hooks

## 适用场景

- 让长期运行的 agent 记住历史决策与用户偏好
- 为日语等多语言 agent 提供不依赖分词的记忆检索
- 通过 MCP 把记忆能力接入 Cursor、Claude Code 等编辑器/CLI
- 存储 API key 等机密并按权限分级检索

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Persistent memory system for AI agents — store, recall, consolidate, and forget.
> L89: |**Library** (`import { MemoryManager } from "abmind"`)|Any Node.js agent|
> L90: |**MCP server** (`abmind mcp`)|Editors + hosts with MCP support|

## 星数曲线

```mermaid
xychart-beta
    title "aksika/abmind 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c7eb520dc97b` · [字段定义](../../DATASET.md)*
