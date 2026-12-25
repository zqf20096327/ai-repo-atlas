# data3oil/factory-ontology

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/data3oil/factory-ontology) · 组织维护 · 中文 README

**面向制造业中小企业的本体驱动 CSV 台账自然语言问答框架**

把结构化台账（CSV）建模为知识图谱并支持自然语言问答：规则引擎给确定性答案并附原始记录证据，问答链路含公理推理、GraphRAG 与混合检索兜底。提供 REST API（鉴权、多租户、溯源、文档入库、人在环本体演进）、MCP server 供 Agent 接入，并带评测基线与 29 道自检门。核心路径纯标准库零依赖，文档向量检索依赖本机 Ollama embedding 与 chromadb；内存图适配 ≤10 万实体规模。维护方声明开源算法原子层 + 配套闭源编排层的双轨结构。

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

- 规则引擎给确定性答案，每条附可回溯的原始记录证据
- MCP server（stdio JSON-RPC，纯标准库）暴露 ask/trace/stats 等只读工具
- 本体自演进人在环闭环：候选提报/确认/回退/版本化
- 内置问答评测集与外部题集，误答题公开可挑战

## 适用场景

- 业务人员不写 SQL 直接用自然语言问台账数据
- 生产批次与原料的正反向溯源
- 把工厂知识库通过 MCP 接入 Claude Desktop/Cursor/自研 Agent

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
    x-axis ["2026-11-26", "2026-11-27", "2026-12-07", "2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 25, 25]
```

2026-11-26 23 → 2026-12-25 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0d52f5204e9f` · [字段定义](../../DATASET.md)*
