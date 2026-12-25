# geoffsmith82/Symposium2023

⭐ 66 · Pascal · MIT · 推送 2026-12-23 · [GitHub](https://github.com/geoffsmith82/Symposium2023) · 个人维护

**给 Delphi 开发者的 AI API 接入示例集**

源于 2023 年 ADUG 研讨会演讲的 Delphi 源码示例集，目标是让 Delphi 用户在其应用中使用 AI 技术。项目为各类 AI 模型构建通用接口以便切换供应商（避免锁定、可按价格更换）。包含约 14 个示例工程，覆盖语音识别、TTS、翻译、图像生成、人脸检测、语音聊天机器人、发票解析及 MCP Server。需在各开发者控制台配置 API Key 方可运行。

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

- 约 14 个 Delphi 示例工程，覆盖语音、翻译、图像、视觉等能力
- 通用 API 设计支持供应商可替换（按价格切换、避免锁定）
- 支持 12 个以上 LLM/云服务供应商的特性对比表（流式/视觉/函数调用等）
- 含 MCP 协议 Server 示例与 GPT Action Server

## 适用场景

- 在 Delphi 应用中接入多种云端 AI API
- 对比不同 LLM 供应商的功能支持情况
- 学习如何在 Delphi 中实现语音识别与 TTS 流程

## 场景标签

`聊天机器人` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L6: The goal of this project is to enable delphi users to be able to use AI technology in their applications. There are 
> L16: The example programs below is an attempt to demonstrate the capabilities available to Delphi programmers today. I h
> L65: |Provider|Streaming|Vision Support|Function Calling|Structured Outputs|Image Generation|Audio Output|

## 星数曲线

```mermaid
xychart-beta
    title "geoffsmith82/Symposium2023 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 65 --> 67
    line [66, 66]
```

2026-11-26 66 → 2026-12-25 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `907e891f6ef5` · [字段定义](../../DATASET.md)*
