# geoffsmith82/Symposium2023

⭐ 66 · Pascal · MIT · 推送 2026-12-27 · [GitHub](https://github.com/geoffsmith82/Symposium2023) · 个人维护

**Delphi 开发者的 AI 能力演示与组件库：统一接口接入多家模型服务**

源自 2023 年 ADUG 研讨会演讲并持续扩充的 Delphi 示例代码集，目标是让 Delphi 用户在其应用中使用 AI 技术。核心是一组 Intelligence 非可视化组件（连接、聊天、嵌入、图像生成、语音合成、语音转写、语音对话），通过设置 Provider 属性在多家云服务间切换，支持流式输出、函数调用、结构化输出与文档附件。示例程序覆盖语音识别、翻译、图像生成、人脸检测、发票抽取、MCP 服务器等场景，包支持 Delphi 11/12/13，依赖 PasDantic 与 ICS 库，API key 存于加密 key store。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TIntelligence 系列组件以统一 Provider 接口切换多家服务（OpenAI/Anthropic/Gemini/DeepSeek/Ollama 等）
- 聊天中途中换 provider、流式输出、函数调用与 JSON 结构化输出
- 覆盖语音对话、图像生成、人脸检测、发票 PDF 抽取、MCP 服务器等十余个示例工程
- API key 存于加密 key store，不经表单保存

## 适用场景

- 在 Delphi VCL/FMX 应用中接入大模型聊天与语音功能
- 对比不同模型服务的输出与价格以避免厂商锁定
- 参考示例实现语音识别、翻译或图像生成的桌面程序

## 场景标签

`图像生成` `语音合成` `语音识别` `人脸识别` · 领域:内容生成

## 证据(README 行号)

> L6: The goal of this project is to enable delphi users to be able to use AI technology in their applications. There are 
> L98: The Intelligence components let you add AI features to an application without writing code for a particular provide
> L116: |**TIntelligenceChat**|`OpenAI`, `OpenAIResponses`, `Azure`, `AzureResponses`, `Anthropic`, `Gemini`, `Groq`, `XAI

## 星数曲线

```mermaid
xychart-beta
    title "geoffsmith82/Symposium2023 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-12-02 66 → 2026-12-31 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9cb8759021a8` · [字段定义](../../DATASET.md)*
