# HimanshuMohanty-Git24/kumokg

⭐ 25 · Python · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/HimanshuMohanty-Git24/kumokg) · [官网](https://himanshumohanty-git24.github.io/kumokg/) · 个人维护

**为编码 agent 构建带出处校验和人工审核的知识图谱**

KumoKG 将任意语料转换为带逐字引文出处的双时态知识图谱：每个节点/边携带引文、表格单元格、JSON 指针等证据并在代码中复验；默认人工两道审核（本体 Gate 1 与边/证据 Gate 2），可切换自主模式。以 Agent Skill 形式供 Codex、Claude Code、Cursor、OpenCode 使用，也提供独立 CLI；支持 GraphRAG 查询（BM25 邻域/PPR/社区）、MCP 服务，以及导出到 10 种数据库并复验导出一致性。抽取可零配置由 agent 自行完成，也可 BYOK 或确定性离线抽取。许可为 PolyForm Noncommercial，另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条边携带逐字引文/单元格/JSON 指针等证据并在代码中复验
- 双时态图谱：被取代事实保留 valid_from/valid_to，可按时间点查询
- 导出到 Neo4j、PostgreSQL、Neptune 等 10 种数据库并断言 100% 节点/边一致性
- 本地 Studio 网页做本体与边审核，仅绑定 127.0.0.1 且离线可用

## 适用场景

- 把项目文档/PDF 构建为可溯源的知识图谱供 agent 引用回答
- 需要审计每条事实来源与变更历史的场景
- 将审核后的图谱入库到 Neo4j/PostgreSQL 等生产数据库
- 通过 MCP 向 agent 提供图谱查询与证据获取工具

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L33: - **Agent-native.** It ships as a self-contained Agent Skill for Codex, Claude Code,
> L5: KumoKG turns any corpus into a provenance-grounded, bi-temporal knowledge graph, puts a human in the loop
> L152: |`query`|GraphRAG: `local` (BM25 neighbourhood), `ppr` (ontology-constrained multi-hop), `lazy-global` (communitie

## 星数曲线

```mermaid
xychart-beta
    title "HimanshuMohanty-Git24/kumokg 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-25"]
    y-axis "stars" 1 --> 27
    line [3, 5, 8, 10, 13, 15, 17, 18, 22, 23, 24, 25, 25]
```

2026-11-30 3 → 2026-12-25 25（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `98c17e83943a` · [字段定义](../../DATASET.md)*
