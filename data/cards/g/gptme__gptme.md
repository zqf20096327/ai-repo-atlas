# gptme/gptme

⭐ 4,549 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**终端里运行的 AI agent CLI：执行 shell、写代码、浏览网页**

运行在终端中的个人 AI agent，可在本地笔记本、ssh、tmux、无头服务器和 CI 中运行。内置 shell、Python、文件读写/patch、Playwright 浏览器、视觉、截图、GitHub、tmux、子 agent、MCP 等工具集，输出可反馈自我纠正。支持插件、技能、Lessons 分层扩展，可配置为持久化自主 agent（gptme-agent-template）。以 pipx 安装，另提供 TUI、Web UI、REST API server 及 Linux/macOS/Windows 桌面应用。LLM 通过外部 provider API 或本地运行时调用，自身不含模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 20+ 工具：shell、ipython、patch、Playwright browser、computer、MCP 等
- 支持 Anthropic/OpenAI/Google/DeepSeek 等云 provider 与 Ollama/vLLM/llama.cpp 本地运行时
- 插件/技能/Lessons 分层扩展体系与 MCP 双向集成（client 与 server）
- gptme-agent-template 提供持久化自主 agent 脚手架与多 agent 协调

## 适用场景

- 在终端里让 agent 写代码、执行命令并自我纠正
- 搭建持续运行的自主 agent（定时任务、任务队列、记忆）
- 通过 Claude Desktop/Cursor 等 MCP 客户端调用 gptme 的 shell/Python 工具
- 接入自有 LLM 订阅或本地模型进行知识型工作

## 场景标签

`AI 助手` `编码 Agent` `浏览器自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L51: Provider-agnostic, local-first, and unconstrained: ships with shell, Python, web,
> L171: - 🤖 **Support for many LLM [providers][docs-providers]**

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4490 --> 4515
    line [4492, 4494, 4496, 4498, 4500, 4502, 4503, 4504, 4506, 4507, 4508, 4509, 4510, 4511, 4509, 4511, 4512, 4511, 4512, 4513]
```

2026-11-25 4,492 → 2026-12-24 4,513（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `133dba17af6d` · [字段定义](../../DATASET.md)*
