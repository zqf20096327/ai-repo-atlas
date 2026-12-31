# snktibor/Nectar-TP-AI-Hackathon

⭐ 13 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/snktibor/Nectar-TP-AI-Hackathon) · 组织维护

**面向转让定价文档的 RAG 多智能体预审计系统**

PwC Hungary AI Hackathon 2026 参赛项目（第 7 名），针对转让定价文档（Master File、Local File、Benchmark 研究、合同、发票）做跨文档一致性检查并预判税务稽查风险。机制：PDF/DOCX 自动分类、语义分块与向量化，6 个专项审计智能体在 Tool-Use 循环中协作，每条结论附来源引用与置信度；可一键生成 PDF 合规报告。前后端分离（React + FastAPI），ChromaDB 本地向量库，未使用 LangChain/LangGraph，作者自研编排。README 未提供安装运行说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个专项审计智能体的多智能体 Tool-Use 协作架构
- 每条审计结论附来源引用、法条背景与置信度
- 混合 dense + BM25 检索（sentence-transformers + rank-bm25）
- 一键生成 20+ 页 PDF 转让定价合规报告

## 适用场景

- 上传转让定价文档集做跨文档一致性预检查
- 审计前预判税务稽查风险点
- 生成客户可交付的合规报告 PDF

## 场景标签

`多智能体` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L17: A **Nectar TP** a *Kerek Barackok* csapat által fejlesztett, domain-specifikus, RAG-alapú multi-ágens pre-audit ren
> L37: * Anthropic Claude API (`anthropic` Python SDK) – saját, szekvenciális *Tool-Use* ágens-orchestráció (LangChain / L

## 星数曲线

```mermaid
xychart-beta
    title "snktibor/Nectar-TP-AI-Hackathon 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f8823a9ae0a5` · [字段定义](../../DATASET.md)*
