# epam/ai-dial-adapter-vertexai

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/epam/ai-dial-adapter-vertexai) · [官网](https://dialx.ai) · 组织维护

**让 Google Vertex AI 的模型通过 AI DIAL API 供 DIAL Core 调用**

LLM Adapter 类组件：实现 AI DIAL API，将 Google Vertex AI 上的聊天补全与嵌入模型统一接入 DIAL Core 的统一协议，每个 Adapter 运行在独立容器中。支持的模型覆盖 Gemini 系列、Claude 系列（由 aidial-adapter-anthropic 服务）、Imagen 文生图、Veo 视频生成、Mistral 及多种嵌入模型，暴露 /tokenize、/truncate_prompt、/configuration 等特性端点，支持 Google Search grounding 与 Code Interpreter 工具。Claude 模型相关请求/响应 API 由 Anthropic adapter 的 README 记载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 AI DIAL API，统一接入 Vertex AI 的语言与嵌入模型
- 支持 chat/completions、embeddings、tokenize、truncate_prompt、configuration 端点
- 覆盖文本、图像（Imagen）、视频（Veo）生成与多模态嵌入
- Gemini 模型支持 thinking 参数配置、Google Search grounding 与 Code Interpreter 工具

## 适用场景

- 在 DIAL 平台中接入 Vertex AI 上的 Gemini、Imagen、Veo 等模型
- 通过统一 OpenAI 风格端点调用多模态嵌入模型
- 在 DIAL Chat 中使用图像生成与编辑、视频生成能力

## 场景标签

`图像生成` `视频生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: LLM Adapters unify the APIs of respective LLMs to align with the Unified Protocol of DIAL Core. Each Adapter operat
> L17: The project implements AI DIAL API for language models and embedding models from Vertex AI.

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-adapter-vertexai 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dca7c85dafd2` · [字段定义](../../DATASET.md)*
