# gomate-community/TrustRAG

⭐ 1,286 · Python · 推送 2026-12-07 · [GitHub](https://github.com/gomate-community/TrustRAG) · [官网](https://gomate-community.github.io/TrustRAG) · 组织维护 · 中文 README

**模块化可配置的 RAG 框架，供开发者构建检索问答应用**

TrustRAG 是一个可配置、模块化的检索增强生成（RAG）框架，定位为可靠输入、可信输出。框架覆盖文档解析与分块（txt/docx/ppt/excel/html/pdf/md）、混合检索（BM25+向量稠密检索）、多种重排方法（BGE 重排器、pointwise/pairwise/setwise LLM 重排）与答案引用生成。组件可按配置文件与环境变量注入替换，另提供 DeepResearch 递归检索流程与 Gradio 风格 Web 应用（127.0.0.1:7860）。由中科院网络数据科学实验室 GoMate 团队开发，支持 pip 与源码安装。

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

- 模块化 RAG 流水线：解析/分块/混合检索/重排/生成可配置替换
- 多种 LLM 重排实现：pointwise、pairwise、setwise 及 BGE 重排
- DeepResearch 递归搜索：意图理解、预算/深度控制、五种动作类型
- 配置驱动：config 文件+环境变量解析模型、端点与密钥

## 适用场景

- 为自有语料搭建检索问答应用
- 构建带引用来源的研究报告生成流程
- 对比不同 LLM 重排策略在检索场景的效果

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L14: TrustRAG is a configurable and modular Retrieval-Augmented Generation (RAG) framework designed to provide **reliabl
> L16: The core design of TrustRAG lies in its **high configurability and modularity**, allowing users to flexibly adjust 

## 星数曲线

```mermaid
xychart-beta
    title "gomate-community/TrustRAG 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09"]
    y-axis "stars" 1282 --> 1288
    line [1283, 1284, 1285, 1286, 1285, 1287, 1286, 1285, 1286, 1286]
```

2026-11-10 1,283 → 2026-12-09 1,286（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `53d9d1031f58` · [字段定义](../../DATASET.md)*
