# data3oil/factory-ontology

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/data3oil/factory-ontology) · 组织维护 · 中文 README

**中小企业把台账/MES/ERP 数据变成可自然语言问答的知识图谱**

CSV 台账驱动的确定性数据问答框架：将结构化数据建模为知识图谱，问答链路依次走规则引擎、公理推理机、GraphRAG 与混合检索兜底，每个答案附可回溯证据。提供 REST API（含溯源、鉴权、多租户、本体自演进接口）与 MCP 服务端（四个只读工具）供 Agent 接入。核心路径纯标准库零依赖，开源算法原子层加闭源编排层的双轨模式，README 明确给出能力与规模边界（内存图≤10万实体）。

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

- 规则引擎给确定性答案，每个答案对得上原始记录并附证据链
- MCP 服务端纯标准库实现，暴露 ask/trace_forward/trace_reverse/stats 四个只读工具
- 本体自演进人在环闭环：候选提报、人拍板并入、版本回退
- 内置 29 道自检门与两套评测集（331 题自证集 + 99 题外部问法集）

## 适用场景

- 工厂业务人员不写 SQL 直接用自然语言查台账数据
- 通过批次/原料做正向与反向质量溯源
- 让 Claude Desktop、Cursor 等客户端通过 MCP 直接查询工厂知识库
- 把 PDF/DOCX 文档入库后做带原文出处的问答检索

## 场景标签

`知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **CSV 台账进，带证据的答案出。** 工厂本体驱动的确定性数据问答框架：把结构化台账变成可自然语言提问的知识图谱，规则引擎给确定答案，每个答案对得上原始记录。
> L37: |`POST /api/ask`|自然语言问答（规则引擎 → 公理推理机 → 逻辑桥 → GraphRAG → 混合检索）|
> L64: 除 REST API 外，同一套知识库也通过 **MCP（Model Context Protocol）** 暴露给 AI Agent。`codes/mcp_server.py` 是纯标准库实现，stdio JSON-RPC 2.

## 星数曲线

```mermaid
xychart-beta
    title "data3oil/factory-ontology 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-07", "2026-12-12", "2026-12-22"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 25]
```

2026-11-23 22 → 2026-12-22 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4ff110f7530b` · [字段定义](../../DATASET.md)*
