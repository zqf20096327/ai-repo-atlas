# DocAILab/XRAG

⭐ 611 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/DocAILab/XRAG) · [官网](https://docailab.github.io/XRAG/) · 组织维护 · 中文 README

**面向研究者的 RAG 核心组件基准评测框架**

XRAG 是一个用于评测高级 RAG 系统基础组件的基准框架：将检索器、嵌入模型、LLM、切分器等模块拆解为可插拔组件，支持向量/BM25/混合/树状检索方法，提供传统指标（F1、MRR、NDCG 等）、LLM 评估指标与深度评估指标三类评测维度，并内置 sequential/conditional/iterative 等五种 orchestrator 实现 agentic RAG。面向开发者和研究者，通过 CLI、WebUI 与 API 服务交付，论文被 ICDE 2026 录用。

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

- 可插拔模块化架构：检索器、嵌入、LLM 均可替换配置
- 三类评测指标：传统指标（F1/EM/MRR/NDCG）、LLM 评估与深度评估（幻觉/偏见等）
- 五种 orchestrator 组织 RAG 执行流程，实现 agentic RAG
- 提供 CLI（xrag-cli）、WebUI 与 API 后端服务三种使用方式

## 适用场景

- 对比不同检索方法与组件配置对 RAG 系统性能的影响
- 为自有文档生成 QA 对并做基准评测
- 通过 API 服务将 RAG 能力接入后端应用

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L63: XRAG is a benchmarking framework designed to evaluate the foundational components of advanced Retrieval-Augmented G
> L68:  - Multiple evaluation dimensions: LLM-based evaluation, Deep evaluation, and traditional metrics
> L103: Orchestrators are used to organize and manage the execution logic and workflow of RAG components, thereby achievin

## 星数曲线

```mermaid
xychart-beta
    title "DocAILab/XRAG 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-15"]
    y-axis "stars" 610 --> 614
    line [612, 613, 612, 611, 612, 611, 611]
```

2026-11-16 612 → 2026-12-15 611（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d81321ba22f3` · [字段定义](../../DATASET.md)*
