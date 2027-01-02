# Minnzen/claude-code-kit

⭐ 32 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Minnzen/claude-code-kit) · 个人维护 · 中文 README

**用 React 构建终端 AI agent CLI 与聊天界面的组件工具包**

面向构建 AI agent CLI 与开发者工具的 React 终端 UI 工具包，由五个 npm 包组成：纯 TS Yoga 布局引擎、终端渲染器、30+ 组件库、headless Agent（含 providers、权限、会话、compaction、实验性 MCP）以及 10 个内置工具。用户可仅做 UI、自带 agent 后端，或让 kit 托管模型调用与权限控制。运行基线为 Node.js 22+ 与 React 19.2，支持 ESM/CJS，MIT 许可，当前版本 0.4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 30+ React 终端组件，含 REPL、流式聊天与键盘交互
- headless Agent 可独立于 UI 运行，管理模型调用、工具与权限
- 10 个内置工具（Bash/Read/Edit/Glob/Grep/WebFetch 等）与并行工具执行
- Provider 无关：支持 Anthropic、OpenAI、Ollama、DeepSeek、Groq 及任意 OpenAI-compatible baseURL

## 适用场景

- 为自己的 agent 后端快速搭一个终端聊天/REPL 界面
- 开发需要文件与 shell 工具调用、权限审批的 coding assistant CLI
- 构建无需模型调用的纯终端 TUI 工具

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A React terminal UI toolkit for AI agent CLIs and developer tools.**
> L63: Use the optional headless Agent if you want the kit to manage model calls, tools and permissions. It runs without t
> L147: - **Provider-agnostic** -- Anthropic, OpenAI, Ollama, DeepSeek, Groq, or any OpenAI-compatible `baseURL`

## 星数曲线

```mermaid
xychart-beta
    title "Minnzen/claude-code-kit 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-02"]
    y-axis "stars" 31 --> 34
    line [33, 32, 32]
```

2026-12-03 33 → 2027-01-02 32（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5511436656e2` · [字段定义](../../DATASET.md)*
