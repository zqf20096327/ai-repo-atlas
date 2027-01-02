# ayder/ayder-cli

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ayder/ayder-cli) · 个人维护

**终端里的多供应商本地 LLM 自主编程 Agent 客户端**

面向终端的多供应商 AI Agent 聊天客户端，支持 Ollama、Anthropic、OpenAI、Gemini 及任意 OpenAI 兼容 API，可本地或云端运行。提供自主编码助手：读取/编辑文件、运行 shell 命令并按可配置迭代上限自主循环；动态 Agent 在后台以独立模型与对话运行任务，主会话按 run ID 收集结果；对话超限时自动摘要续接。工具调用默认需确认，文件工具限定于项目目录，并支持插件、MCP 服务器与技能扩展。需 Python 3.12+，推荐 uv 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /provider 命令在 Ollama/Claude/Gemini/OpenAI 兼容 API 间切换，各供应商独立配置
- 动态 Agent 以自有模型和对话在后台运行任务，主会话按 run ID 收集结果
- 长对话达到模型上下文限制时自动摘要后继续
- 工具调用需确认、文件工具限定项目目录，并可放入容器运行

## 适用场景

- 在终端用本地模型自主完成改代码、修测试等开发任务
- 让多个后台 Agent 并行处理任务后汇总结果
- 不进 IDE、不注册账号，按项目目录授权使用编码助手

## 场景标签

`编码 Agent` `多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: A multi-provider AI agent chat client for your terminal. ayder supports Ollama, Anthropic Claude, OpenAI, Gemini,
> L10: ayder-cli is a light, portable agent for your terminal. You choose the model, on your own machine or in the cloud, 
> L14: - **Agentic workflow** -- the LLM reads files, edits code, runs shell commands, and iterates autonomously with conf

## 星数曲线

```mermaid
xychart-beta
    title "ayder/ayder-cli 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f0b8ab10d335` · [字段定义](../../DATASET.md)*
