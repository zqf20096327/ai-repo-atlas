# geoffsmith82/Symposium2023

⭐ 66 · Pascal · MIT · 推送 2027-01-01 · [GitHub](https://github.com/geoffsmith82/Symposium2023) · 个人维护

**为 Delphi 开发者提供可切换 AI 供应商的组件库与示例集**

源自 2023 年 ADUG 演讲的示例代码库，核心是一组 Delphi 非可视组件（TIntelligenceConnection/Chat/Embeddings/ImageGen/TextToSpeech/SpeechToText/LiveSpeechToText/VoiceChat/MCPServer），通过统一的 Provider 抽象接入多家云端 AI 服务，支持聊天、嵌入、图像生成、语音转写与实时语音对话；附带约 20 个演示程序覆盖问答、发票信息抽取、翻译、图像描述、人脸检测、编码 Agent 与 MCP 天气服务器。组件支持 Delphi 11/12/13，VCL/FMX/控制台可用，语音相关组件暂不支持 Android 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 Provider 抽象：TIntelligenceConnection 切换 14 种聊天服务供应商，中途可换
- 9 个非可视组件覆盖聊天/嵌入/图像生成/TTS/语音转写/实时语音/MCP 工具调用
- 示例程序含发票 JSON 抽取、Embedding 问答、 wake word 检测、编码 Agent
- API key 存于加密 key store，不在表单中保存

## 适用场景

- 在 Delphi VCL/FMX 应用中添加聊天与文档问答功能
- 通过统一接口在多家 AI 供应商间切换以比较价格
- 构建使用麦克风与扬声器的实时语音对话程序
- 编写接入 MCP 服务器工具的聊天应用

## 场景标签

`语音 Agent` `文档问答` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L6: The goal of this project is to enable delphi users to be able to use AI technology in their applications. There are 
> L102: The Intelligence components let you add AI features to an application without writing code for a particular provid
> L122: |**TIntelligenceChat**|`OpenAI`, `OpenAIResponses`, `Azure`, `AzureResponses`, `Anthropic`, `Gemini`, `Groq`, `XAI

## 星数曲线

```mermaid
xychart-beta
    title "geoffsmith82/Symposium2023 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-12-04 66 → 2027-01-02 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7d093e949dca` · [字段定义](../../DATASET.md)*
