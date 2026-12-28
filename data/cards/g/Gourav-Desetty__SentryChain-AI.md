# Gourav-Desetty/SentryChain-AI

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-08-23 · [GitHub](https://github.com/Gourav-Desetty/SentryChain-AI) · 个人维护

**面向 SLA 审计的混合 RAG 合规检测系统，自动识别违约并生成索赔依据**

读取 SLA 合同 PDF，解析条款后存入 Pinecone 向量库并通过 Neo4j 知识图谱交叉引用，结合 Tavily 实时新闻监测违约事件，生成带条款、罚则与证据的判定结果。内置两层防护（确定性关键词输入过滤 + LLM 校验输出数字与条款引用），并用 RAGAS 在 12 题合成测试集上评测。提供 FastAPI REST 接口与 Streamlit 前端，以 Docker Compose 部署；Neo4j 需自行指向托管实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义向量检索与 Neo4j 图遍历结合的混合 RAG
- 输入关键词过滤 + 输出 LLM 校验的两层防护
- RAGAS 评测指标公开（Faithfulness ~0.97）
- REST API 覆盖上传、查询、实时监测全流程

## 适用场景

- 云服务宕机后自动核对 SLA 条款并生成索赔判定
- 将合同监测集成进采购或合同管理系统
- 对 SLA 合同进行自然语言问答

## 场景标签

`RAG` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L28: SentryChain AI is an end-to-end agentic pipeline that:
> L47: Combines **semantic vector search** with **structured graph traversal** for high-precision clause retrieval. Contra

## 星数曲线

```mermaid
xychart-beta
    title "Gourav-Desetty/SentryChain-AI 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-27 10 → 2026-12-28 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1ada3d081273` · [字段定义](../../DATASET.md)*
