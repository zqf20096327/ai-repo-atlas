# nekko-labs/nekko-agent

⭐ 23 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nekko-labs/nekko-agent) · [官网](https://nekkoagent.com) · 组织维护

**本地运行的私有 AI 代理与内置模型服务器桌面应用**

开源桌面应用，把本地模型运行、在线服务商接入与代理工作流合并在一个应用中：内置 Local Model Server 可从 Hugging Face 搜索下载并运行模型，也可连接 Ollama、LM Studio、vLLM 或 ChatGPT/Claude 订阅、OpenAI/Anthropic API key、OpenRouter。提供代码读写与逐行审批、Context Inspector 请求透明化、Privacy Shield 敏感值替换、定时任务、子代理，以及 Local Web UI、CLI 与 MCP 服务器三种引擎入口。MIT 许可，本地工作在配置后可离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Local Model Server，可从 Hugging Face 搜索、下载并运行模型
- 支持 MCP 服务器，同一引擎可从 Claude Code、Codex、Cursor 等客户端驱动
- Context Inspector 展示每次请求的文件、指令、记忆与 token 数；Privacy Shield 在文本发往云模型前替换敏感值
- iOS/Android 原生应用配对，手机端跟进对话并批准命令（beta）

## 适用场景

- 在本地离线运行模型进行私有 AI 对话与代码协作
- 按聊天切换本地与在线模型（ChatGPT/Claude/OpenRouter 等）
- 用 MCP 客户端把同一代理引擎接入现有开发工作流
- 定时自动化任务与子代理拆分并行工作

## 场景标签

`AI 助手` `编码 Agent` `推理引擎` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **nekkoagent.com** · The personal, local AI agent you can trust: private local AI and a built-in model server in one
> L17: - **Fast local models.** Search, download and run models from Hugging Face with the built-in Local Model Server, or
> L24: - **CLI and MCP.** Drive the same engine from Claude Code, Codex, Cursor or any MCP client. See CLI and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "nekko-labs/nekko-agent 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-24", "2026-12-26"]
    y-axis "stars" 19 --> 24
    line [20, 21, 23, 23]
```

2026-12-05 20 → 2026-12-26 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `67bab7467427` · [字段定义](../../DATASET.md)*
