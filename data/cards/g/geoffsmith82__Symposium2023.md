# geoffsmith82/Symposium2023

⭐ 66 · Pascal · MIT · 推送 2026-12-27 · [GitHub](https://github.com/geoffsmith82/Symposium2023) · 个人维护

**面向 Delphi 开发者的 AI 能力示例集与通用组件库**

源自 2023 年 ADUG 研讨会演讲的 Delphi 代码集合，并持续扩展。包含聊天、嵌入、发票信息抽取、翻译、语音识别、语音合成、图像生成、人脸检测等约 20 个示例程序，核心是一组 Intelligence 非可视组件（TIntelligenceConnection/Chat/Embeddings/ImageGen/TextToSpeech/SpeechToText），通过设置 Provider 属性切换云服务商，API key 存于加密密钥库。支持 VCL/FMX/控制台应用，需要 Delphi 11-13 与 PasDantic 库，各云 API 需自行在开发者控制台申请。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 6 个非可视 Intelligence 组件覆盖聊天、嵌入、图像生成与语音转换
- 通过 Provider 属性切换服务商，对话中可中途更换供应商
- LLM 特性矩阵逐家标注流式、视觉、函数调用、结构化输出支持情况
- 包含 MCP 服务器与控制台编码 Agent 等示例

## 适用场景

- 在 Delphi 应用中接入多家 LLM 与语音、图像 API
- 学习各 AI 能力（识别、生成、转录）的 Delphi 调用方式
- 在多家服务商之间切换以调整成本或避免锁定

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: The goal of this project is to enable delphi users to be able to use AI technology in their applications. There are 
> L96: The Intelligence components let you add AI features to an application without writing code for a particular provide
> L113: |**TIntelligenceChat**|`OpenAI`, `OpenAIResponses`, `Azure`, `Anthropic`, `Gemini`, `Groq`, `XAI`, `Mistral`, `Dee

## 星数曲线

```mermaid
xychart-beta
    title "geoffsmith82/Symposium2023 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-11-29 66 → 2026-12-28 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `96b91e2a7359` · [字段定义](../../DATASET.md)*
