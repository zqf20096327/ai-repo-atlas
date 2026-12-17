# OpenAgentHQ/localmem-mcp

⭐ 10 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/OpenAgentHQ/localmem-mcp) · [官网](https://openagenthq.github.io/localmem-mcp/) · 个人维护

**给 AI agent 提供本地化持久记忆的 MCP 服务器**

基于 SQLite 与本地嵌入（fastembed）的 MCP 记忆服务器：agent 通过 store/search/recall 三个工具保存与按语义检索事实、决策、偏好，检索为本地余弦相似度加 FTS5 关键词加成的混合方式，不调用 LLM。数据存于单一 SQLite 文件，嵌入在设备端计算，仅首次使用时从 Hugging Face 下载约 90MB 嵌入模型，之后完全离线。提供 Python 库、CLI（含导出/导入 JSONL）与环境变量配置。面向使用 MCP 客户端（Claude Code、Cursor 等 20+ agent）的开发者。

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

- MCP 三工具：store_memory / search_memory / recall_memory，加 memory_stats
- 本地余弦相似度 + FTS5 关键词加成的混合检索，召回路径无 LLM 调用
- 单一 SQLite 文件存储，嵌入 float32 blob 与文本同行
- 提供 Python 库、CLI（add/search/recall/export/import）与环境变量配置

## 适用场景

- 让编码 agent 跨会话记住项目决策与偏好
- 本地存储记忆、数据不出机器的隐私需求
- 多项目将记忆分别指向不同数据库文件
- 用 CLI 直接查看、导出/导入记忆数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: localmem-mcp — give your AI agent a memory that never leaves your machine
> L92: recall never calls an LLM. `search_memory` is local cosine similarity plus an
> L117: MCP client (Claude Code, Cursor, Claude Desktop, OpenClaw…)

## 星数曲线

```mermaid
xychart-beta
    title "OpenAgentHQ/localmem-mcp 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-17 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `d069c33c8b95` · [字段定义](../../DATASET.md)*
