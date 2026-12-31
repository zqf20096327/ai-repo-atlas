# data3oil/factory-ontology

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/data3oil/factory-ontology) · 组织维护 · 中文 README

**帮中小企业把台账数据变成可自然语言问答的知识图谱**

以 CSV 台账为输入的确定性数据问答框架：一条命令把结构化台账建模为本体知识图谱（N-Triples），问答链路按规则引擎 → 公理推理机 → 逻辑桥 → GraphRAG → 混合检索依次兜底，答案附带可回溯的原文证据。提供 CLI、REST API（71 条路由，含鉴权、多租户、溯源与本体自演进端点）与纯标准库 MCP server。换行业只改词典/schema/公理集；文档检索依赖本机 Ollama embedding 与 chromadb，缺依赖时降级；规模上限为内存图台账级（≤10 万实体）。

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

- 规则引擎+本体 GraphRAG+向量混合检索的多级问答链路，答案带原文证据
- REST API、CLI 与纯标准库 MCP server 三种接入方式，只读工具暴露给 Agent
- 本体自演进人在环闭环：候选提报→人确认并入→版本化→可回退
- 29 道自检门与两套独立评测集（自证 331 题 + 外部 99 题）公开误答挑战

## 适用场景

- 业务人员不写 SQL 直接用自然语言查工厂台账数据
- 对批次/原料做正反向溯源和扫码溯源
- 让 Claude Desktop、Cursor 等 Agent 通过 MCP 连上工厂知识库
- PDF/DOCX 文档入库后按出处检索原文

## 场景标签

`知识图谱` `RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **CSV 台账进，带证据的答案出。** 工厂本体驱动的确定性数据问答框架：把结构化台账变成可自然语言提问的知识图谱，规则引擎给确定答案，每个答案对得上原始记录。
> L37: |`POST /api/ask`|自然语言问答（规则引擎 → 公理推理机 → 逻辑桥 → GraphRAG → 混合检索）|
> L64: 除 REST API 外，同一套知识库也通过 **MCP（Model Context Protocol）** 暴露给 AI Agent。`codes/mcp_server.py` 是纯标准库实现，stdio JSON-RPC 2.

## 星数曲线

```mermaid
xychart-beta
    title "data3oil/factory-ontology 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-12", "2026-12-22", "2026-12-26", "2026-12-31"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 25, 26, 26]
```

2026-12-02 24 → 2026-12-31 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bc9c9e3f600a` · [字段定义](../../DATASET.md)*
