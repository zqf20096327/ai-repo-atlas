# MikhailNikitin9/ai-memory-engine

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/MikhailNikitin9/ai-memory-engine) · 个人维护

**为 AI 编码代理提供本地持久记忆与代码上下文检索服务**

面向 AI 编码代理的本地记忆与搜索服务：索引项目 markdown 文档，通过代码图 JSON 文件（由 graphify 等外部工具生成，引擎只读取不构建）检索代码结构，回答时先按内容哈希增量更新索引，合并全文、标识符、语义（Qwen3 嵌入模型）与代码图四路搜索，经 reranker 重排后输出带文件、行号、标题的片段。接入方式为 MCP、REST 与命令行。仅标记格式支持 markdown；README 声明仅在 macOS Apple Silicon 上运行过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四路搜索（全文/标识符/语义/代码图）按倒数排名融合后由 Qwen3-Reranker 重排
- 回答前按内容哈希增量更新索引，并标注 nothing found/weak match 等状态
- 本地运行：服务、PostgreSQL 与两个 llama.cpp 模型进程均在 127.0.0.1
- 提供 MCP、REST 与 bin/mem 命令行三种接入方式

## 适用场景

- 让编码代理快速取得带出处的项目上下文片段
- 跨会话保持项目决策记录与代码结构的可检索状态
- 在本地多项目环境统一管理代理的记忆与检索

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: A local memory and search service for AI coding agents. Instead of reading whole files to find one fact, an
> L24: - **Three ways in:** MCP (for agents), REST, and the command line `bin/mem`.
> L199: 2. **Four searches run side by side** (`mem status` calls them *legs*), each returning up to 20 candidates: full t

## 星数曲线

```mermaid
xychart-beta
    title "MikhailNikitin9/ai-memory-engine 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `66000a6225b3` · [字段定义](../../DATASET.md)*
