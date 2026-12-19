# data3oil/factory-ontology

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/data3oil/factory-ontology) · 组织维护 · 中文 README

**给中小制造企业的工厂数据自然语言问答框架**

读取 CSV 台账生成本体知识图谱，通过规则引擎、公理推理机、GraphRAG 与向量混合检索的链路回答自然语言问题，答案附可回溯的证据。提供 CLI、REST API 与 MCP 服务器三种接口，含人在环的本体自演进、多租户与鉴权等工程能力。面向业务人员与实施方，将 MES/ERP/台账变为可问答资产；规模上限为台账级（≤10 万实体），核心路径零依赖，非结构化文档检索依赖本机 Ollama embedding 与 chromadb。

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

- 确定性规则引擎生成答案，每条附证据并可正向/反向溯源
- 29 道自检门与两套问答评测集（331 题自动集 + 31 题外部集）
- MCP 服务器让 Claude Desktop、Cursor 等 Agent 直连知识库
- 换行业只换词典/schema/公理集，已注册 21 个行业知识库

## 适用场景

- 让业务人员不写 SQL 直接用自然语言查工厂台账
- 按批次/原料做质量追溯（正向与反向溯源）
- 把知识库接入 Claude Desktop 或自研 Agent 供其提问
- 本地化部署做企业数据资产问答，数据不出厂

## 场景标签

`知识图谱` `RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **CSV 台账进，带证据的答案出。** 工厂本体驱动的确定性数据问答框架：把结构化台账变成可自然语言提问的知识图谱，规则引擎给确定答案，每个答案对得上原始记录。
> L24: 不想 clone 仓库，也可 `pip install factory-ontology`，然后 `factory-ontology ask "..."`；config 与示例数据随包安装，换目录即可跑（CI 的 `packagi
> L64: 除 REST API 外，同一套知识库也通过 **MCP（Model Context Protocol）** 暴露给 AI Agent。`codes/mcp_server.py` 是纯标准库实现，stdio JSON-RPC 2.

## 星数曲线

```mermaid
xychart-beta
    title "data3oil/factory-ontology 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-07", "2026-12-12", "2026-12-19"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-20 22 → 2026-12-19 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d36a2a514a6` · [字段定义](../../DATASET.md)*
