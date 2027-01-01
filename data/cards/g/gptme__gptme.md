# gptme/gptme

⭐ 4,605 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**在终端运行的本地 AI agent，写代码、执行命令、浏览网页**

gptme 是运行于终端的个人 AI agent，可在笔记本、ssh、tmux、无头服务器和 CI 中运行。内置 shell、Python、文件读写、Playwright 浏览器、视觉、截图、tmux、subagent、MCP 等工具，输出反馈给模型实现自我修正。支持 Anthropic、OpenAI、DeepSeek 等多家服务商，可通过现有 ChatGPT 订阅或本地 Ollama 等服务器使用。扩展体系包括插件、技能、课程与钩子；提供 TUI、Web UI、REST API 服务器，以及 Linux/macOS/Windows 桌面应用。以 pip/pipx 安装，开源免费。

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

- 内置 20+ 工具：shell、Python、文件 patch、Playwright 浏览器、桌面控制、subagent 等
- 多服务商接入：Anthropic/OpenAI/DeepSeek 等，可复用 ChatGPT 订阅或经 Ollama/llama.cpp 本地运行
- 分层扩展：插件、技能（Anthropic 格式）、课程系统、生命周期钩子、MCP 双向集成
- 多形态交付：CLI、Textual TUI、可自托管的 Web UI 与 REST API、桌面应用

## 适用场景

- 在终端里让 agent 写代码、跑命令并自我修正
- 通过 ssh/tmux/CI 在无头服务器上运行自治 agent
- 用本地模型搭建数据不出本机的 agent 工作流
- 基于 gptme-agent-template 构建自己的持久化 agent

## 场景标签

`AI 助手` `编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L55: Free and open-source. Works with Anthropic, OpenAI, Google, SpaceXAI, DeepSeek, OpenRouter, Requesty,
> L197: |Tool|Description|

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4490 --> 4615
    line [4500, 4502, 4503, 4504, 4506, 4507, 4508, 4509, 4510, 4511, 4509, 4511, 4512, 4511, 4512, 4513, 4549, 4575, 4590, 4598, 4604, 4605, 4605]
```

2026-12-03 4,500 → 2027-01-01 4,605（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `417fb171cae0` · [字段定义](../../DATASET.md)*
