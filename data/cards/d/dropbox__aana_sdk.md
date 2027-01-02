# dropbox/aana_sdk

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/dropbox/aana_sdk) · [官网](https://www.mobiuslabs.com/) · 组织维护

**给开发者的多模态 ML 应用构建与部署框架**

Aana SDK 是一个用于构建多模态应用的 Python 框架，基于 Ray 分布式计算框架实现模型在单机或集群上的部署与扩展，支持视觉、音频、语言模型及 RAG 系统。核心机制包括：根据端点定义自动生成 API 与文档、输入输出类型自动校验、流式输出、后台任务队列，以及预定义部署（如 Whisper ASR、vLLM、Hugging Face Transformers、HQQ 量化）。通过 PyPI 或 GitHub 源码（uv 管理）安装，核心依赖默认最小化，按 extras 安装部署专属依赖。README 声明 SDK 仍在开发中，部分功能未完全实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Ray 的单机/集群模型部署与扩展
- 自动生成 API 与文档，端点输入输出类型校验
- 集成 Whisper、vLLM、Transformers、Haystack 等预定义部署
- 流式输出与后台任务队列支持

## 适用场景

- 在集群上大规模部署语音、视觉、语言模型
- 构建视频转写、视频摘要等多模态应用
- 为应用自动生成 API 与文档
- 搭建基于 RAG 的搜索或推荐系统

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L12: Aana SDK is a powerful framework for building multimodal applications. It facilitates the large-scale deployment of
> L17: - **Scalability**: Aana is designed to be scalable. It is built on top of Ray, a distributed computing framework, a
> L55:  - Aana SDK has integrations with various machine learning models and libraries: Whisper, vLLM, Hugging Face Transf

## 星数曲线

```mermaid
xychart-beta
    title "dropbox/aana_sdk 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-28", "2027-01-02"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-12-18 57 → 2027-01-02 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4c822a60d859` · [字段定义](../../DATASET.md)*
