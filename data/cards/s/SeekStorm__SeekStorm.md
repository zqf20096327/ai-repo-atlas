# SeekStorm/SeekStorm

⭐ 1,953 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/SeekStorm/SeekStorm) · [官网](https://seekstorm.com) · 个人维护

**Rust 混合搜索引擎：词法+向量检索的库/多租户服务器**

用 Rust 实现的搜索引擎，以三种形态提供：进程内库、多租户 REST 服务器、面向 AI agent 的 MCP 服务器。检索侧包含倒排索引（BM25F 排名、6 种分词器、39 种语言词干化）与 IVF 向量索引（多向量、量化、RRF 融合），两者可按查询选择或混合。文档索引后立即可搜索，支持字段过滤、分面、地理邻近、容错补全。服务器提供内嵌 Web UI、CSV/JSON/NDJSON/PDF 摄取与多种语言 SDK，Docker 镜像可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词法、向量、混合三种查询模式，RRF 融合，过滤与分面在向量搜索期间生效
- 内嵌 Model2Vec 推理生成嵌入，或导入外部嵌入；F32/I8 与量化
- 内置 MCP 服务器，将词法/向量/混合搜索作为 agent 工具暴露
- 同一二进制索引在库、服务器、云端通用，无需重建索引

## 适用场景

- 为应用或网站搭建带分面、容错、即时搜索的产品/站点搜索
- 通过 MCP 为 RAG 与 agent 提供检索工具
- 对自有 JSON/CSV/NDJSON/PDF 数据建搜索
- 以库形式嵌入应用内部，无需独立服务器进程

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Sub-millisecond lexical, vector &amp; hybrid search in Rust.
> L48: |🤖 **Agent-ready**|Built-in MCP server for RAG and agentic search.|
> L204: * **RAG and agent retrieval**: hybrid search over MCP, searchable the moment a document is indexed.

## 星数曲线

```mermaid
xychart-beta
    title "SeekStorm/SeekStorm 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1940 --> 1954
    line [1941, 1942, 1943, 1942, 1943, 1944, 1945, 1946, 1945, 1946, 1947, 1946, 1952, 1953, 1953]
```

2026-12-03 1,941 → 2027-01-02 1,953（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ae3563178b1b` · [字段定义](../../DATASET.md)*
