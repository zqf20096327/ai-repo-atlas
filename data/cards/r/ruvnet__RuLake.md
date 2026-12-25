# ruvnet/RuLake

⭐ 18 · Rust · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/ruvnet/RuLake) · [官网](https://ruv.io) · 个人维护

**为 AI Agent 提供免向量库的本地记忆快照缓存与检索**

位于向量库/湖仓之前的缓存检索层：从 BigQuery、Snowflake、Athena、Delta Lake、Iceberg 等仓库导出嵌入，生成 ruvec1 快照后在宿主机本地执行缓存搜索，每个检索结果附带加密指纹回执，拒绝被篡改或过期数据。以 MCP 服务器形式提供 8 个检索工具（search/verify/explain/refresh），并作为 Claude Code 插件市场安装包分发，另有基因组和量子模拟工具组。MIT/Apache-2.0 双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 缓存向量快照并在宿主机本地运行搜索，无需自建向量数据库
- 每次回答附加密回执，篡改或过期数据被拒绝
- 以 MCP 服务器与 Claude Code 插件市场两种形式分发，支持 Rust/Python/Node/WASM 五种安装路径
- 内置 5 个基因组工具与 5 个量子模拟工具

## 适用场景

- 为 Agent 提供无需向量数据库的本地记忆检索
- 从数据仓库导出嵌入后在本地缓存查询
- 需要验证检索结果来源与新鲜度的 Agent 工作流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: ruLake caches vector snapshots and attaches a witness to each generation. The stock MCP server serves in-memory col
> L44: # Claude Code, Cursor, Cline — install the marketplace (ADR-009)
> L69: |🎯|**18 ready-to-use tools**|8 retrieval (search / verify / explain / refresh) + 5 genomic + 5 quantum|

## 星数曲线

```mermaid
xychart-beta
    title "ruvnet/RuLake 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-26 16 → 2026-12-25 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7c9c199c13f5` · [字段定义](../../DATASET.md)*
