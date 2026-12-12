# tobi-kern/nextjs-ai-chat-ui

⭐ 8 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/tobi-kern/nextjs-ai-chat-ui) · 个人维护 · 中文 README

**自托管的 Next.js 多模型 AI 聊天界面（NextChat 社区分支）**

基于 Next.js、React 与 TypeScript 构建的聊天界面项目，是 NextChat 的社区分支，由 tobi-kern 维护。支持接入 OpenAI、Claude、Gemini、DeepSeek、百度、阿里、讯飞、ChatGLM、字节、SiliconFlow、302.AI 等多家 API，通过环境变量配置密钥与地址；提供 Vercel 一键部署、Docker 镜像与 Windows/macOS/Linux 客户端，数据存于浏览器本地，支持访问密码控制、MCP 功能（需 ENABLE_MCP）、提示词模板、聊天记录压缩与多语言界面，另有面向企业的私有化定制版本说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过环境变量接入多家 LLM API（OpenAI/Azure/Claude/Gemini/DeepSeek/百度/阿里/讯飞/ChatGLM/字节等）
- 支持 MCP（Model Context Protocol），构建时需设 ENABLE_MCP=true
- 支持 Vercel 一键部署、Docker 部署与桌面客户端
- 通过 CUSTOM_MODELS/VISION_MODELS 环境变量自定义模型列表与视觉模型

## 适用场景

- 自托管一个网页端多模型 AI 聊天界面
- 企业内按环境变量配置多个模型密钥供团队使用
- 配合 RWKV-Runner 或 LocalAI 使用自部署的 LLM

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **Self-hosted AI chat interface built with Next.js, React and TypeScript.**
> L13: ✨ Light and Fast AI Assistant,with Claude, DeepSeek, GPT4 & Gemini Pro support.
> L21: NextChatAI / iOS APP / Web App Demo / Desktop App / Enterprise Edition

## 星数曲线

```mermaid
xychart-beta
    title "tobi-kern/nextjs-ai-chat-ui 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-10 8 → 2026-12-12 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c79a1e6856ec` · [字段定义](../../DATASET.md)*
