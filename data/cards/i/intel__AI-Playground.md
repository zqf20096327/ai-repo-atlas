# intel/AI-Playground

⭐ 1,067 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/intel/AI-Playground) · 组织维护

**Intel Arc GPU AI PC 上的本地生图、生视频与聊天应用套件**

Intel 开源的生成式 AI 桌面应用套件，提供聊天助手、图像生成与编辑、视频生成、代码辅助、语音转换与文档 RAG 等功能，可完全离线运行于带 Intel Core Ultra/Arc GPU 的 PC，也支持 NVIDIA RTX GPU（实验性）。模型侧通过 Llama.cpp（GGUF/Vulkan）与 OpenVINO 加载本地模型，可选 Hybrid Cloud 模式用用户自己的 API key 接入托管的前沿模型。面向消费者与 AI 爱好者，提供 Windows/Linux 安装包，源码方式基于 Node.js/Electron 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 聊天、图像生成/编辑、视频生成、语音与 RAG 集成于单一应用，支持离线运行
- 本地后端支持 Llama.cpp（Vulkan）与 OpenVINO，含 Model Manager 下载管理模型
- Agentic 聊天与 MCP 工具调用，可连接内置媒体工具与外部应用（如 Blender）
- Home Agent 支持经 Telegram/Slack/LAN 网页从手机远程操作家中 PC

## 适用场景

- 在没有网络的 PC 上离线使用聊天、生图、生视频功能
- 不将个人照片或敏感文档上传第三方服务的前提下本地处理
- 通过 Game Agent/Quick Coder 生成 HTML 小游戏
- 用手机经 Telegram 或局域网网页远程调用家里 PC 上的 AI 功能

## 场景标签

`图像生成` `视频生成` `RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Welcome to AI Playground open source project and AI PC generative AI application suite. This application provides a 
> L16: As a local alternative to cloud AI services, AI Playground is intended to give consumers and AI curious prosumers e
> L17: - Chat Assistant: One preset for vision, reasoning, document RAG, tool calling, and MCP—run image, video, and editi

## 星数曲线

```mermaid
xychart-beta
    title "intel/AI-Playground 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1040 --> 1069
    line [1042, 1043, 1044, 1047, 1048, 1049, 1050, 1052, 1054, 1055, 1058, 1060, 1062, 1064, 1065, 1066, 1067]
```

2026-11-20 1,042 → 2026-12-19 1,067（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `97384ba046f8` · [字段定义](../../DATASET.md)*
