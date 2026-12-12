# intel/AI-Playground

⭐ 1,062 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/intel/AI-Playground) · 组织维护

**Intel AI PC 用户的本地生成式 AI 应用套件**

Intel 开源的 AI PC 生成式 AI 应用，提供聊天、图像生成与编辑、视频生成、代码辅助、文档检索、语音识别与合成等功能。后端按硬件模式配置 Llama.cpp、OpenVINO、ComfyUI 等组件，支持 Intel Core Ultra/Arc GPU 及实验性 NVIDIA RTX；也可选配置 API key 接入云端模型（Hybrid Cloud）。面向消费者与 AI 爱好者，定位为无需自行管理后端框架的本地/离线单应用。提供 Windows/Linux 安装包及源码构建方式。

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

- 集成 Llama.cpp 与 OpenVINO 运行 GGUF/LLM 与图像扩散模型
- Chat Assistant 预设覆盖视觉、RAG、工具调用与 MCP
- Home Agent 支持经 Telegram/Slack/LAN 网页远程调用本机 AI Playground
- 可选 Hybrid Cloud 模式用 API key 接入托管模型

## 适用场景

- 在 Intel Arc GPU 笔记本上离线运行聊天与图像/视频生成
- 不想把个人数据上传第三方服务的本地生成式 AI 使用
- 通过手机远程控制家中 PC 的 AI 应用执行任务

## 场景标签

`聊天机器人` `图像生成` `视频生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: Welcome to AI Playground open source project and AI PC generative AI application suite. This application provides a 
> L16: As a local alternative to cloud AI services, AI Playground is intended to give consumers and AI curious prosumers e
> L17: - Chat Assistant: One preset for vision, reasoning, document RAG, tool calling, and MCP—run image, video, and editi

## 星数曲线

```mermaid
xychart-beta
    title "intel/AI-Playground 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1038 --> 1062
    line [1040, 1041, 1042, 1043, 1044, 1047, 1048, 1049, 1050, 1052, 1054, 1055, 1058, 1060]
```

2026-11-13 1,040 → 2026-12-12 1,060（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `91d335efe234` · [字段定义](../../DATASET.md)*
