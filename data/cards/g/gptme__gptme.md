# gptme/gptme

⭐ 4,598 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**在终端运行的个人 AI Agent，自带本地工具执行任务**

运行于终端环境的个人 AI Agent，可在笔记本、SSH、tmux、无头服务器与 CI 中运行；内置 shell、Python、文件读写/补丁、浏览器、视觉、截图、GitHub、tmux、子 Agent、记忆等工具集。支持插件、技能与 Lessons 三层扩展，可作为 MCP 客户端与服务器双向工作，并通过 gptme-agent-template 搭建持久自主 Agent（git 工作区、运行循环、多 Agent 协调）。通过 pipx 安装，另提供桌面应用与自托管 Web UI。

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

- 内置 18+ 工具：shell、ipython、patch、browser、vision、computer、subagent、MCP 等
- 多模型接入：Anthropic/OpenAI/Google/DeepSeek 等，或经 Ollama/llama.cpp 本地运行
- MCP 双向支持（客户端加载外部服务器，服务端暴露工具给 Claude Desktop/Cursor）
- gptme-agent-template 提供 git 跟踪工作区、定时运行循环与多 Agent 协调

## 适用场景

- 在终端里让 AI 直接写代码、跑命令、改文件并提交 GitHub
- 搭建持续运行的自主 Agent 处理定时任务与 GitHub 监控
- 用本地模型在无头服务器/CI 环境执行 Agent 工作流
- 把 gptme 的 shell/Python 工具通过 MCP 暴露给其他 AI 客户端

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L52: vision, and everything else an agent needs.
> L189: gptme equips the AI with a rich set of built-in tools:

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme 星数(近 22 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4488 --> 4608
    line [4498, 4500, 4502, 4503, 4504, 4506, 4507, 4508, 4509, 4510, 4511, 4509, 4511, 4512, 4511, 4512, 4513, 4549, 4575, 4590, 4598, 4598]
```

2026-11-30 4,498 → 2026-12-29 4,598（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `66d5865452e6` · [字段定义](../../DATASET.md)*
