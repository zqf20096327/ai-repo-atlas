# genkit-ai/aws-bedrock-js-plugin

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/genkit-ai/aws-bedrock-js-plugin) · [官网](https://genkit-ai.github.io/aws-bedrock-js-plugin/) · 个人维护

**让 Genkit 应用接入 AWS Bedrock 模型的社区插件**

genkitx-aws-bedrock 是 Google Genkit 框架的社区插件，通过 AWS 官方 API（Converse/InvokeModel）接入 Bedrock 模型，帮助使用 Genkit 的 JavaScript 开发者在同一框架内调用 Bedrock 上的文本生成、结构化输出、工具调用、嵌入、重排与图像生成模型。插件处理 AWS 凭证配置、跨区域推理配置文件、提示缓存、推理签名回传等细节，以 npm/pnpm 包形式分发，需按 Genkit 版本匹配插件版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持文本生成、工具调用（toolChoice）、结构化输出与扩展思考（reasoning）
- 支持嵌入（Titan/Cohere/Nova 多模态）、Cohere Rerank 3.5 重排与图像生成模型
- 支持提示缓存 cachePoint、guardrailConfig、latency-optimized 等按次配置
- 支持多种 AWS 认证方式与环境变量/配置文件区域解析

## 适用场景

- 在 Genkit 应用中调用 Bedrock 上的 Claude/Nova 等模型生成文本
- 为 Genkit 流程添加带工具调用的对话能力
- 用 Titan/Cohere 模型生成嵌入并做文档重排
- 生成图像并将媒体结果嵌入 Genkit 响应

## 场景标签

 · 领域:LLM 基础设施/模型接入

## 证据(README 行号)

> L14: **`genkitx-aws-bedrock`** is a community plugin for using AWS Bedrock APIs with
> L17: This Genkit plugin allows the use of AWS Bedrock through their official APIs.

## 星数曲线

```mermaid
xychart-beta
    title "genkit-ai/aws-bedrock-js-plugin 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `374839f21b97` · [字段定义](../../DATASET.md)*
