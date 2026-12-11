# gptme/gptme

⭐ 4,508 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**在终端运行的本地优先 AI Agent，可写代码、执行命令、浏览网页**

一个在任意有终端的环境（本地笔记本、SSH、tmux、无头服务器、CI）运行的命令行个人 AI Agent。内置 shell、Python、文件读写/patch、Playwright 浏览器、视觉、桌面控制、GitHub、tmux、MCP 等工具集，支持插件、技能（Anthropic 格式）与 Lessons 扩展体系，可作 MCP 客户端与 MCP 服务端，并支持通过 ACP 接入 Zed/JetBrains 编辑器。提供 Web UI、REST API 服务器、gptme-agent-template 持久自主 Agent 脚手架。面向开发者的编码与知识型工作场景。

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

- 内置 20+ 工具：shell、ipython、patch/morph、browser、vision、computer、subagent、mcp 等
- 插件、Skills、Lessons、Hooks 分层扩展体系
- 双向 MCP（客户端与服务端）与 ACP 编辑器集成
- gptme-agent-template 提供持久自主 Agent 脚手架（运行循环、记忆、多 Agent 协调）

## 适用场景

- 在终端让 Agent 直接写代码、运行命令并自我修正
- 在 Zed/JetBrains 编辑器中作为编码 Agent 使用
- 搭建持续运行的持久自主 Agent（定时/事件驱动）
- 通过 MCP 将本地 shell/Python 工具暴露给 Claude Desktop、Cursor 等客户端

## 场景标签

`编码 Agent` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L52: vision, and everything else an agent needs.
> L153:  - Executes code in your local environment with the [shell][docs-tools-shell] and [python][docs-tools-python] tool

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4468 --> 4511
    line [4471, 4476, 4478, 4482, 4486, 4487, 4488, 4489, 4490, 4492, 4494, 4496, 4498, 4500, 4502, 4503, 4504, 4506, 4507, 4508, 4508]
```

2026-11-12 4,471 → 2026-12-11 4,508（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `eb6e2c6cd0af` · [字段定义](../../DATASET.md)*
