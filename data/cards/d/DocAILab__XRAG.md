# DocAILab/XRAG

⭐ 611 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/DocAILab/XRAG) · [官网](https://docailab.github.io/XRAG/) · 组织维护 · 中文 README

**面向研究者的 RAG 核心组件基准评测框架**

用于评测高级 RAG 系统基础组件的基准框架：将检索器、嵌入模型、LLM、分块策略等模块拆解为可插拔组件，逐项分析不同配置对整体性能的影响。评测维度覆盖传统指标（F1/EM/MRR/Hit@K/MAP/NDCG）、LLM 评估指标（Faithfulness/Relevancy/Correctness）与深度评估（Contextual Precision/Recall、Hallucination、Bias）。提供 xrag-cli 命令行、WebUI 交互界面与 API 后端服务，支持从文档自动生成 QA 对，论文被 ICDE 2026 接收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可插拔模块化设计：检索器、嵌入、LLM 可自由组合配置
- 多维度评测指标：传统指标 + LLM 评估 + 深度评估（幻觉/偏见）
- 五种 orchestrator 组织 RAG 工作流，实现 agentic RAG 方法
- 支持 CLI、WebUI 与 API 服务三种交互方式，可从文档自动生成 QA 对

## 适用场景

- 为自建 RAG 系统选型时对比不同检索器与 LLM 配置的效果
- 研究者复现和评测各类 RAG 方法（self-rag、adaptive-rag 等）
- 通过 API 将评测能力接入现有流水线

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L61: XRAG is a benchmarking framework designed to evaluate the foundational components of advanced Retrieval-Augmented G
> L65: - **🔍 Comprehensive Evaluation Framework**:
> L66:  - Multiple evaluation dimensions: LLM-based evaluation, Deep evaluation, and traditional metrics

## 星数曲线

```mermaid
xychart-beta
    title "DocAILab/XRAG 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-20", "2026-12-02", "2026-12-03"]
    y-axis "stars" 555 --> 618
    line [601, 605, 611, 560, 611, 612, 613, 612, 611, 611]
```

2026-10-31 601 → 2026-12-03 611（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `e35b43a957a3` · [字段定义](../../DATASET.md)*
