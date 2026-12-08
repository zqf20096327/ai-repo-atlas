# alfredfrancis/ai-chatbot-framework

⭐ 2,189 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管的团队 AI 助手平台：每人一个带沙盒与文件的 agent**

自托管的 AI agent 应用：每个用户获得一个带持久 workspace 的 Docker 沙盒，agent 通过 read/write/edit/bash 四个工具读写文件、运行代码、连接应用（MCP/OAuth）、执行定时任务，并维护 context.md 与 memory.md 文件记忆。支持 Claude/OpenAI/Ollama/vLLM 等 LangChain 聊天提供方，用户可自带 key。面向非开发者团队成员，管理员可管理成员角色与月度预算。需自行部署服务器，部署前需按文档配置 gVisor、网络命名空间与防火墙等宿主机安全项。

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

- 每用户一个 Docker 沙盒（持久 /workspace、资源限制、gVisor 隔离）
- 支持多模型后端：Claude/OpenAI/Ollama/vLLM/LiteLLM 等，用户自带 key
- MCP 应用连接：本地服务器跑在沙盒内，远程走 OAuth，一键接入 Linear/Notion 等
- 子 agent 并行拆分任务，chat 走 Agent Client Protocol 可被编辑器接入

## 适用场景

- 团队自托管，每人一个处理文件与定时任务的私人助手
- 让 agent 读写个人文件并运行代码完成日常工作
- 接入 Notion/Linear 等应用由 agent 代为操作
- 用个人预算额度管理成员的模型用量

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  A self-hosted AI agent for everyone on your team.
> L25: Most agent tools are built for developers. This one is built for people who just want work done: they type
> L27: things. You run it on your own server, with the model of your choice, and every user's work stays in

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2163 --> 2192
    line [2165, 2166, 2167, 2168, 2182, 2183, 2185, 2186, 2188, 2187, 2188, 2189, 2190, 2189, 2190, 2190]
```

2026-11-08 2,165 → 2026-12-08 2,190（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f4cf8a8c4a40` · [字段定义](../../DATASET.md)*
