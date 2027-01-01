# anmolgupta262186-ctrl/ContextForge

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/anmolgupta262186-ctrl/ContextForge) · 个人维护

**本地 LLM 聊天的持久记忆与 token 预算上下文引擎**

面向本地 LLM 聊天的记忆引擎：从用户对话中抽取带出处与有效期的事实存入 SQLite，用 MiniLM 向量检索与 BM25 混合排序，按可追溯的 token 预算将证据打包进提示词，并提供 Context Inspector 展示候选评分与打包决策。可选启用 Neo4j GraphRAG、压缩与 agentic 模式。基准评估显示默认配置较全历史基线减少 58.2% 输入 token、25 例 Recall@10 为 94%，作者自述结果受单一评审者与单机设置限制。通过 setup.sh 或 Docker Compose 在 Linux x86_64 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化记忆带出处、修订与有效期，Memory Explorer 可检索编辑
- MiniLM 向量 + BM25 混合排序与可追溯 prompt token 预算
- 附带冻结基准夹具的 v1.0 复现评测与 10,000 条记录扩展性测试
- 支持可选 GraphRAG/压缩/agentic 配置开关

## 适用场景

- 长对话中检索用户此前给出的事实并控制 token 开销
- 需要查看证据如何被排序打包进提示词的调试场景
- 在离线/本地环境运行带记忆的 LLM 聊天
- 复现检索策略对比基准

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: Long chat histories mix important facts with unrelated or outdated details. Sending the entire transcript consumes i
> L16: - **Hybrid ranking.** Fuse MiniLM vector search and BM25 with reciprocal rank fusion. Gate by relevance, then rank 
> L17: - **Traceable prompt budgets.** Reserve room for instructions, the query, recent turns and the reply. The Context I

## 星数曲线

```mermaid
xychart-beta
    title "anmolgupta262186-ctrl/ContextForge 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-28 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `aba70f6083ce` · [字段定义](../../DATASET.md)*
