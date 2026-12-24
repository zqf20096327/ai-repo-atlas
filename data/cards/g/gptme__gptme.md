# gptme/gptme

⭐ 4,513 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**在终端运行的 AI agent：用本地工具写代码、执行命令、浏览网页**

以 CLI 为核心的个人 AI agent，可在笔记本、ssh、tmux、无头服务器与 CI 流水线中运行；内置 shell、Python、文件读写补丁、浏览器（Playwright）、视觉、计算机操作等工具，输出回喂以支持自我修正。采用 provider-agnostic 设计，支持多家 LLM API、订阅账号接入或经 Ollama 等本地运行。提供 TUI、Web UI、REST API 服务端与 MCP/ACP 双向集成，并附持久自主 agent 脚手架（agent-template）。通过 pipx 安装，桌面端提供 Linux/macOS/Windows 应用。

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

- 内置 20+ 工具：shell、ipython、patch/morph、browser、computer、subagent、MCP 等
- Provider-agnostic：Anthropic/OpenAI/Google/DeepSeek/OpenRouter 等，或本地经 Ollama、llama.cpp 运行
- 分层扩展系统：Python 插件、Anthropic 格式 skills、lessons 上下文注入、hooks
- MCP 双向（客户端+服务端）、ACP 协议、跨 harness 共享记忆

## 适用场景

- 在终端里让 agent 写代码、执行命令并自我修正
- 在 ssh/无头服务器/CI 中运行脚本化 agent 任务
- 搭建持续运行的持久自主 agent（定时任务、任务队列、多 agent 协作）
- 自托管 Web UI 通过浏览器与 agent 对话

## 场景标签

`AI 助手` `编码 Agent` `浏览器自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L51: Provider-agnostic, local-first, and unconstrained: ships with shell, Python, web,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e5fc885f4cd2` · [字段定义](../../DATASET.md)*
