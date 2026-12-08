# gomate-community/TrustRAG

⭐ 1,286 · Python · 推送 2026-12-06 · [GitHub](https://github.com/gomate-community/TrustRAG) · [官网](https://gomate-community.github.io/TrustRAG) · 组织维护 · 中文 README

**面向开发者的可配置模块化 RAG 框架**

TrustRAG 是一个 Python 编写的检索增强生成框架，强调可靠输入与可信输出。核心机制为高配置化与模块化，组件可替换注入：支持 BM25 与向量混合检索、多种重排方式（BGE、pointwise/pairwise/setwise 等 LLM 重排）、多格式文档解析与分块、引用生成，并提供 DeepResearch/DeepSearch 的递归搜索流程与研究报告生成。支持 pip 与源码安装，提供 Docker 部署与配置驱动（环境变量/配置文件）的在线与本地模型运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化 RAG 组件：BM25/向量混合检索、BGE 与 LLM 多种重排策略
- DeepResearch 递归搜索流程，支持子查询拆解与研究报告生成
- 支持 Milvus/Qdrant 向量库引擎与 OpenAI 兼容 API 及本地 transformers 模型
- 多格式文档解析（text/docx/ppt/excel/html/pdf/md）与引用生成

## 适用场景

- 构建企业内部文档的检索问答系统
- 为检索问答场景定制检索与重排流水线
- 需要引用溯源的 RAG 问答应用
- 进行深度信息检索并生成研究报告

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L14: TrustRAG is a configurable and modular Retrieval-Augmented Generation (RAG) framework designed to provide **reliabl
> L16: The core design of TrustRAG lies in its **high configurability and modularity**, allowing users to flexibly adjust 
> L294: |configs/online.json|OpenAI-compatible API|OpenAI-compatible API|–|`python app.py`|

## 星数曲线

```mermaid
xychart-beta
    title "gomate-community/TrustRAG 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1282 --> 1288
    line [1283, 1284, 1285, 1286, 1285, 1287, 1286, 1285, 1286, 1286]
```

2026-11-08 1,283 → 2026-12-08 1,286（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8b378f7358ba` · [字段定义](../../DATASET.md)*
