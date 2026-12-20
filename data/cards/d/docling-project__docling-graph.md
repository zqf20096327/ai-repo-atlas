# docling-project/docling-graph

⭐ 1,022 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/docling-project/docling-graph) · 组织维护

**将非结构化文档转换为可查询知识图谱的工具包**

Docling Graph 把文档先转换为经校验的 Pydantic 对象，再构建带语义关系的有向知识图谱，面向化学、金融、法律等需要精确实体连接的场景。支持两条抽取路径：经 Docling 的本地 VLM 抽取，以及经 LiteLLM 路由到 vLLM、Ollama 本地运行时或 OpenAI、Gemini 等 API 提供商的 LLM 抽取。图谱基于 NetworkX 构建，每个节点带确定性 provenance 属性指向来源片段与页面；支持多图谱确定性合并、CSV/Cypher 导出，并可从文档示例或 OWL/LinkML 等本体生成 Pydantic 模板。默认安装不含 PyTorch，本地 PDF/图像转换需 docling extra 或远程 docling-serve。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档→Pydantic 对象→NetworkX 有向知识图谱的完整管线
- 节点自带确定性 provenance，指回来源 chunk 与页面，无需额外 LLM 调用
- 从示例文档或 OWL/LinkML/JSON Schema 本体生成抽取模板，模板可 lint 校验
- 多图谱确定性合并，支持批量 Cypher 导出

## 适用场景

- 把化学文献、财报、法律文件抽成实体关系图谱
- 从发票等示例文档自动归纳抽取模板
- 将多个来源的图谱合并为一个可审计的知识库
- 把图谱导出为 Cypher 导入图数据库

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L23: Docling-Graph turns documents into validated **Pydantic** objects, then builds a **directed knowledge graph** with 
> L27: This toolkit supports two extraction paths: **local VLM extraction** via Docling, and **LLM-based extraction** rout
> L35: - **💎 Build:** Pydantic to NetworkX directed graphs with stable IDs and deterministic provenance.

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling-graph 星数(近 21 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 940 --> 1029
    line [947, 948, 950, 957, 982, 989, 995, 998, 1000, 1003, 1005, 1006, 1008, 1012, 1013, 1014, 1015, 1016, 1021, 1022, 1022]
```

2026-11-21 947 → 2026-12-20 1,022（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6a4cd8bba8c9` · [字段定义](../../DATASET.md)*
