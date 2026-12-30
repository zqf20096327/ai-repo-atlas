# epam/ai-dial-adapter-bedrock

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/epam/ai-dial-adapter-bedrock) · [官网](https://dialx.ai) · 组织维护

**为 DIAL 平台统一接入 AWS Bedrock 各厂商语言模型的适配器**

实现 AI DIAL API 的 Bedrock 适配器：将 AWS Bedrock 上的语言模型与嵌入模型 API 对齐到 DIAL Core 的统一协议，运行于独立容器中。支持 chat/completions 端点，部分模型提供 /tokenize、/truncate_prompt 与 /configuration 端点；按模型基于 Converse API、Bedrock API 或 Anthropic SDK 实现，并区分模态（文本/图像/文档输入、文本与图像生成）。Claude 模型由单独的 aidial-adapter-anthropic 承接，本仓库文档引用其 README。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入 Bedrock 上 Anthropic、Meta、Mistral、Amazon、Cohere、DeepSeek、Qwen 等多家厂商模型
- 支持 openai 风格 /chat/completions 端点及可选 /tokenize、/truncate_prompt、/configuration
- 多模态：图像/文档输入到文本，以及 Stable Diffusion 等 text-to-image 模型
- 按模型区分 Converse API / Bedrock API / Anthropic SDK 三种实现路径

## 适用场景

- 在 DIAL 平台上统一调用 AWS Bedrock 的多家厂商模型
- 为应用接入 Bedrock 上的文本与图像生成能力
- 需要 tokenize、截断提示等辅助端点的 LLM 网关部署

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: LLM Adapters unify the APIs of respective LLMs to align with the Unified Protocol of DIAL Core. Each Adapter operat
> L17: The project implements AI DIAL API for language models and embedding models from AWS Bedrock.
> L129: 1. Converse API - the single API unifying different chat completion models

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-adapter-bedrock 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5e3c5c9973aa` · [字段定义](../../DATASET.md)*
