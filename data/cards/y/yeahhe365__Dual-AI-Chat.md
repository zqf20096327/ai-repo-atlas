# yeahhe365/Dual-AI-Chat

⭐ 347 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/yeahhe365/Dual-AI-Chat) · [官网](https://c3d98006.dual-ai-chat-dvb.pages.dev/) · 个人维护 · 中文 README

**双 AI 辩论协作后给出综合答案的聊天应用**

基于 React 19 与 TypeScript 构建的 AI 聊天应用：用户提问后由两个角色不同的 AI 代理（Cognito 负责逻辑推理与事实核查，Muse 负责挑战假设与补充视角）辩论协作，最终综合输出答案。通过 OpenAI Chat Completions 兼容接口连接云端或本地模型，两个代理可分别指定模型 ID。提供共享记事本作为两个 AI 的外部记忆，支持 Markdown/KaTeX 渲染、Diff 对比、图片上传理解，可经 Docker 以服务端代理模式部署以隐藏 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 AI 辩证系统：一个提问触发 Cognito 与 Muse 两个代理协作
- OpenAI Chat Completions 兼容接口，可接云端 API 或 Ollama、LM Studio 等本地端点
- 共享协作记事本作为两个 AI 的外部记忆，支持 Diff 视图与多步撤销
- Docker 服务端代理模式，API Key 不出现在浏览器请求体

## 适用场景

- 想对同一问题获得两个视角并综合的答案
- 用本地 Ollama/LM Studio 模型搭建双角色对话
- 对比不同模型分别担任逻辑与创意角色时的回答差异

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: **Dual AI Chat** 是一个基于 React 19 构建的下一代 AI 聊天应用。它引入了 **“协作智能”** 的概念，通过两个性格迥异的 AI 代理——**Cognito (逻辑)** 和 **Muse (创意)*
> L26: ### 🧠 双 AI 辩证系统
> L32: 通过 OpenAI Chat Completions 兼容接口连接云端或本地模型：

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/Dual-AI-Chat 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-10", "2026-12-19", "2026-12-20"]
    y-axis "stars" 345 --> 350
    line [349, 348, 346, 347, 347]
```

2026-11-21 349 → 2026-12-20 347（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `fe6f35262917` · [字段定义](../../DATASET.md)*
