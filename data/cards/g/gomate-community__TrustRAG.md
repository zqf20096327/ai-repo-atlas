# gomate-community/TrustRAG

⭐ 1,287 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/gomate-community/TrustRAG) · [官网](https://gomate-community.github.io/TrustRAG) · 组织维护 · 中文 README

**可配置模块化 RAG 框架：检索增强问答与深度搜索**

面向检索增强问答场景的 Python 框架，以高可配置与模块化为核心：文档解析支持 text/docx/ppt/excel/html/pdf/md 多格式，提供 BM25+向量混合检索、索引构建与持久化、多种重排策略（BGE、pointwise/pairwise/setwise 等 LLM 重排）、引用生成与生成器配置。2025 年起加入 Deep Search/DeepResearch 功能，通过子查询拆解、递归迭代与动作判定（answer/reflect/search/read/coding）生成研究报告。支持 pip/源码安装与 Docker 部署，配置经环境变量与 JSON 文件解析。由中科院网络数据科学与技术重点实验室 GoMate 团队完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 与稠密向量混合检索，支持索引构建、增量添加与存储加载
- 多种 LLM 重排实现：BGE、pointwise、pairwise（allpair/bubblesort）、setwise
- DeepResearch 递归搜索流程：子查询拆解、token/深度预算控制、动作判定
- 配置驱动：defaults→config 文件→TRUSTRAG_ 环境变量三级解析

## 适用场景

- 搭建企业内部文档的检索问答应用
- 基于 DeepSearch 生成深度研究报告
- 自定义检索/重排/生成组件的 RAG 实验
- 解析多格式文档并构建向量索引

## 场景标签

`RAG` `文档解析` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L14: TrustRAG is a configurable and modular Retrieval-Augmented Generation (RAG) framework designed to provide **reliabl
> L16: The core design of TrustRAG lies in its **high configurability and modularity**, allowing users to flexibly adjust 
> L169: Below is a reference configuration for a hybrid retriever `HybridRetriever`, where `HybridRetrieverConfig` is comp

## 星数曲线

```mermaid
xychart-beta
    title "gomate-community/TrustRAG 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1284 --> 1289
    line [1285, 1286, 1287, 1288, 1287, 1287]
```

2026-12-03 1,285 → 2027-01-02 1,287（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `139f28284b48` · [字段定义](../../DATASET.md)*
