# kurcontko/mnemotree

⭐ 17 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kurcontko/mnemotree) · [官网](https://pypi.org/project/mnemotree/) · 个人维护

**为 LLM agent 提供本地持久化、溯源优先的记忆库**

Mnemotree 以 SQLite/FTS5/sqlite-vec 为存储，逐字保存消息并在回忆时返回原始片段及发言人与时间，默认写入与召回路径均不运行 LLM。检索采用 BM25 与向量余弦融合（RRF），证据按 token 预算打包并附候选追踪；读写按 namespace 隔离，单事务提交保证持久性。以 Python 库发布，另提供 MCP server（uvx 运行）、可选 HTTP 服务与 CLI；旧版 0.4.0 的 MemoryCore 与可插拔后端已被移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐字存取原文，默认写入与召回不运行 LLM
- FTS5 BM25 与 sqlite-vec 向量搜索经 RRF 融合，支持可选重排
- 证据按精确 token 预算打包，附带候选与丢失追踪
- 提供 MCP server、HTTP 服务（AML Add/Search API）与评估 CLI

## 适用场景

- 让 Claude Code/Codex 等 MCP 客户端获得跨会话的本地记忆
- 为自己的后端提供多用户记忆存储与检索 API
- 对记忆检索方案做 AML/LoCoMo 等基准评估与消融对比

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Local, source-first memory for LLM agents: SQLite, FTS5 and sqlite-vec.
> L17: Mnemotree stores every message exactly as written and recalls the original passages
> L137: `mnemotree-mcp` gives Claude Code, Claude Desktop, Codex and other MCP clients the

## 星数曲线

```mermaid
xychart-beta
    title "kurcontko/mnemotree 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 18
    line [12, 13, 14, 15, 16, 17, 17]
```

2026-12-02 12 → 2026-12-31 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f6c48a4b676e` · [字段定义](../../DATASET.md)*
