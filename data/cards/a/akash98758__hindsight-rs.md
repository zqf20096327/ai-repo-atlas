# akash98758/hindsight-rs

⭐ 3 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/akash98758/hindsight-rs) · [官网](https://github.com/akash98758/hindsight-rs) · 个人维护

**给 AI agent 提供本地持久记忆的 Rust 引擎，单二进制+SQLite**

用 Rust 实现的 AI agent 记忆引擎：将事实与经验存入单个 SQLite 文件，通过 TEMPR 四路检索（稠密语义、FTS5 BM25、实体图激活、时间窗口）经 RRF 融合与重排后返回上下文。提供 CLI、Rust 库、嵌入式 REST API 与 MCP stdio 服务器四种接口，支持事实固化（consolidation）、心智模型与带引用的反思合成。默认离线运行（哈希嵌入+启发式抽取），可选接入任意 OpenAI 兼容端点（含 Ollama）获得模型级质量。预编译包覆盖 Linux/macOS/Windows，也可用 cargo 从源码安装。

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

- 单二进制+单 SQLite 文件，无需 Python/Postgres/外部向量库/API key，完全离线可用
- TEMPR 四路检索（语义/BM25/实体图/时间）以 RRF 融合，recall 支持 --explain 查看各路得分
- 固化机制按 proof_count 精炼 observation 而非堆叠近似重复
- MCP stdio 服务器可接入 Claude Desktop、Cursor 等 MCP 客户端

## 适用场景

- 给长期运行的编程 agent 添加跨会话的项目持久记忆
- 为 CLI 工具型 agent 提供本地记忆而不部署额外服务
- 在无网络的边缘/离线环境中运行 agent 记忆

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L10: Inspired by Hindsight, **hindsight-rs gives AI agents persistent, local-first memory.** Store facts and experiences
> L16: > This is a Rust memory *engine*, not a thin client. The CLI, library, REST server, and MCP server all run in one p
> L41: |Providers|Offline `LocalHashEmbedder` + `HeuristicLlm`, or `OpenAiEmbedder` + `OpenAiLlm` via any OpenAI-compatibl

## 星数曲线

```mermaid
xychart-beta
    title "akash98758/hindsight-rs 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `13c792772529` · [字段定义](../../DATASET.md)*
