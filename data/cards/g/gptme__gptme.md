# gptme/gptme

⭐ 4,508 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**在终端运行的个人 AI agent：执行 shell、写代码、浏览网页**

以 CLI 为主要形态的个人 AI agent，可在本地环境、ssh、tmux、无头服务器与 CI 中运行；内置 shell、Python、文件读写与 patch、浏览器（Playwright）、视觉、计算机使用等工具，输出反馈给模型以自我修正。可经插件、技能与 lessons 扩展，支持 MCP 客户端/服务器双向集成与 ACP 编辑器接入，并提供 gptme-agent-template 构建持久化自主 agent。通过 pipx 安装，需自行配置模型 provider 或本地推理服务。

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

- 内置 20+ 工具：shell、ipython、patch/morph 编辑、浏览器、视觉、桌面控制、MCP 加载等
- 分层扩展系统：Python 插件、Anthropic 格式技能、lessons 上下文注入、生命周期 hooks
- 跨 harness 共享的本地 Markdown 记忆库，含 Claude Code 与 Codex 集成
- MCP 双向集成与 ACP 支持，可作为 Zed/JetBrains 中的编码 agent

## 适用场景

- 在终端里让 agent 读写代码、执行命令并自我修正
- 接入自己的 OpenAI/Anthropic 订阅或本地 Ollama 模型做日常知识工作
- 用 agent-template 搭建长期运行的持久化自主 agent
- 作为 MCP server 把本地 shell/Python 工具暴露给 Claude Desktop 等客户端

## 场景标签

`编码 Agent` `AI 助手` `浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L55: Free and open-source. Works with Anthropic, OpenAI, Google, SpaceXAI, DeepSeek, OpenRouter, Requesty,
> L171: - 🤖 **Support for many LLM [providers][docs-providers]**

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme 星数(近 21 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 4467 --> 4511
    line [4470, 4471, 4476, 4478, 4482, 4486, 4487, 4488, 4489, 4490, 4492, 4494, 4496, 4498, 4500, 4502, 4503, 4504, 4506, 4507, 4508]
```

2026-11-11 4,470 → 2026-12-10 4,508（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a2a394e5aff6` · [字段定义](../../DATASET.md)*
