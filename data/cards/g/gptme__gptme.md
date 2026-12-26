# gptme/gptme

⭐ 4,575 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**终端里的个人 AI agent CLI，自带本地工具集**

运行于终端的命令行 agent：内置 shell、Python、文件读写/补丁、Playwright 浏览器、视觉、截图、tmux、GitHub CLI、subagent、MCP 等工具，输出回喂模型以自我修正。支持插件、Skills（Anthropic 格式）、Lessons 与 Hooks 扩展体系；可作为 MCP server 暴露本地工具给 Claude Desktop/Cursor，支持 ACP 协议；通过 gptme-agent-template 可搭建持久化自主 agent（git 跟踪工作区、定时运行循环、任务队列、多 agent 协调）。提供 TUI、Web UI、REST API server 与桌面应用（AppImage/macOS/Windows）。通过 pipx 安装。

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

- 内置 shell/Python/文件补丁/浏览器/视觉等本地工具集
- 插件、Skills、Lessons、Hooks 分层扩展体系
- MCP 双向支持：客户端加载外部服务器，也可作 MCP server 暴露本地工具
- gptme-agent-template 支持持久化自主 agent 与多 agent 协调

## 适用场景

- 在终端中让 agent 写代码、执行命令并自我修正
- 搭建持续运行的自主 agent（定时任务、记忆、任务队列）
- 把本地 shell/Python 工具通过 MCP 暴露给 Claude Desktop 或 Cursor
- 接入自有模型订阅或本地 Ollama/vLLM 后端运行 agent

## 场景标签

`多智能体` `浏览器自动化` `代码生成` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L51: Provider-agnostic, local-first, and unconstrained: ships with shell, Python, web,
> L248: - **MCP client:** discover and load external MCP servers as gptme tools.

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4489 --> 4582
    line [4496, 4498, 4500, 4502, 4503, 4504, 4506, 4507, 4508, 4509, 4510, 4511, 4509, 4511, 4512, 4511, 4512, 4513, 4549, 4575]
```

2026-11-27 4,496 → 2026-12-26 4,575（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f3ec68bcdf98` · [字段定义](../../DATASET.md)*
