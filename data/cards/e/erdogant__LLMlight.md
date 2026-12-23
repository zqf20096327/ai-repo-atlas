# erdogant/LLMlight

⭐ 20 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/erdogant/LLMlight) · 个人维护

**本地轻量运行 LLM 的 Python 代理编排框架**

LLMLight 是一个 Python 包，用于在本地以最少依赖运行大语言模型，提供与多种模型的统一交互接口，支持 GGUF 模型和本地 API 端点。内置功能包括提示词细粒度控制（System/温度/Top P 等）、多种嵌入策略（TF-IDF/BOW/BERT/BGE-Small）、Naive RAG 与 RSE 检索、全局推理与分块上下文策略、视频内存的本地存储以及 PDF 文档读取处理。通过 PyPI 安装，文档与示例托管在 GitHub Pages。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一端点连接不同本地模型，支持 GGUF 与本地 API 端点
- 多种嵌入策略（TF-IDF/BOW/BERT/BGE-Small）与 Naive RAG、RSE 检索
- 细粒度提示词控制（Query/Instructions/System/温度/Top P 等）
- 本地 PDF 读取处理与视频内存本地存储

## 适用场景

- 在本地运行 LLM 并保持提示词的细粒度控制
- 对 PDF 文档做检索增强问答
- 为复杂查询构建分块或全局推理的上下文策略

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: LLMLight is a Python package for running Large Language Models (LLMs) locally with minimal dependencies. It provide
> L26: |**Local LLM Support**|Run LLMs locally with minimal dependencies.|
> L30: |**Advanced Retrieval Methods**|Supports Naive RAG with fixed chunking and RSE (Relevant Segment Extraction).|

## 星数曲线

```mermaid
xychart-beta
    title "erdogant/LLMlight 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-07", "2026-12-13", "2026-12-21", "2026-12-23"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-11-24 16 → 2026-12-23 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2f6a9c300ffa` · [字段定义](../../DATASET.md)*
