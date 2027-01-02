# data3oil/factory-ontology

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/data3oil/factory-ontology) · 个人维护 · 中文 README

**让中小企业用自然语言问答工厂台账数据的本地知识图谱框架**

将 CSV 结构化台账转成本体知识图谱，规则引擎给确定性答案并附证据；核心路径纯 Python 标准库、无需 LLM、数据本地化。可选 extras 提供 REST API、LLM 兜底、GraphRAG 与向量混合检索（依赖本机 Ollama embedding 与 chromadb）、MCP 服务供 Agent 接入。提供 29 项自检门与两套评测基线；台账级规模（≤10 万实体）。面向制造业及多行业中小企业的业务人员与部署方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性规则引擎问答，每个答案带可回溯的原始记录证据
- MCP 服务（stdio JSON-RPC）供 Claude Desktop/Cursor 等客户端连接知识库
- 人在环的本体自演进：候选提报、人工确认、版本化与回退
- 29 项自检门与 331 题/99 题两套独立评测基线

## 适用场景

- 业务人员不写 SQL 直接问台账数据
- 工厂本地部署溯源与质检问答，数据不出厂
- 让 AI Agent 通过 MCP 连接工厂知识库做问答与追溯

## 场景标签

`知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **CSV 台账进，带证据的答案出。** 工厂本体驱动的确定性数据问答框架：把结构化台账变成可自然语言提问的知识图谱，规则引擎给确定答案，每个答案对得上原始记录。
> L9: > cites its source records; the core path needs no LLM and keeps data on-premise. Python standard
> L214: - **数据形态**：最适配结构化台账（单表/多表 CSV）。非结构化文档（PDF/DOCX/TXT/MD）经 `/api/admin/doc/ingest` 入库后可被问答的 doc 分支检索，答案附原文切块出处，不生成编造内

## 星数曲线

```mermaid
xychart-beta
    title "data3oil/factory-ontology 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 25, 26, 26]
```

2026-12-04 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `66ec867c2010` · [字段定义](../../DATASET.md)*
