# gptme/gptme

⭐ 4,605 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**终端内运行的本地优先个人 AI agent，写代码、执行命令、浏览网页**

在终端中运行的个人 AI agent CLI，可在笔记本、ssh、tmux、无头服务器与 CI 管道中运行。内置 shell、Python、文件读写补丁、Playwright 浏览器、视觉、computer use 等工具，输出回喂以自我纠错；支持插件、技能（Anthropic 格式）、Lessons 与 Hooks 的分层扩展，兼容 MCP 客户端/服务器与 ACP。提供 Web UI、REST API 服务器、TUI 及 Linux/macOS/Windows 桌面应用，通过 pipx 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 shell/ipython/patch/browser/vision/computer 等工具集
- 分层扩展：插件、Skills、Lessons、Hooks 与 gptme-contrib 社区包
- MCP 双向支持：作为客户端加载外部服务器，也可作为 MCP 服务器暴露工具
- 跨 harness 共享的本地 Markdown 记忆库（含 Claude Code/Codex 集成）

## 适用场景

- 在终端里让 agent 代写并运行代码、修改文件、提交到 GitHub
- 自托管 Web UI 在浏览器中对话并访问全部工具
- 基于 gptme-agent-template 构建自己的持久化自主 agent
- 通过 MCP 服务器把 shell/Python 工具暴露给 Claude Desktop 或 Cursor

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L55: Free and open-source. Works with Anthropic, OpenAI, Google, SpaceXAI, DeepSeek, OpenRouter, Requesty,
> L194: gptme equips the AI with a rich set of built-in tools:

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4488 --> 4615
    line [4498, 4500, 4502, 4503, 4504, 4506, 4507, 4508, 4509, 4510, 4511, 4509, 4511, 4512, 4511, 4512, 4513, 4549, 4575, 4590, 4598, 4604, 4605]
```

2026-12-02 4,498 → 2026-12-31 4,605（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d25658443df4` · [字段定义](../../DATASET.md)*
