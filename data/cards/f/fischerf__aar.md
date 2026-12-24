# fischerf/aar

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/fischerf/aar) · [官网](https://fischerf.github.io/aar/) · 个人维护

**本地优先的 provider 无关编码 Agent 框架，CLI/TUI/IDE 多形态运行**

用 Python 实现的编码 Agent 框架，核心是精简执行循环、类型化事件模型、沙箱化工具执行与可插拔传输层。同一 Agent 可通过 CLI、TUI、HTTP/SSE Web API 或嵌入代码运行，并通过 ACP 协议接入 Zed、VS Code 等编辑器。提供商可中途切换（/model），会话持久化为 JSONL，支持上下文压缩、子 Agent、三级自动发现的扩展系统与 MCP 工具接入。需 Python 3.12.2+，未发布到 PyPI，从 GitHub 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供商无关：Anthropic、OpenAI、Ollama、Gemini 及 OpenAI 兼容端点可切换，会话内 /model 热切换
- 多运行形态：CLI、TUI、HTTP/SSE Web API、ACP（Zed/VS Code）与代码嵌入
- 子 Agent 机制：继承父级沙箱与审批回调，能力上限不超过父级
- 三级自动发现的扩展系统与五个第一方扩展（权限门、路径保护、git 检查点等）

## 适用场景

- 在 Zed 或 VS Code 里通过 ACP 接入编码 Agent
- 用本地 Ollama 模型跑全离线、无遥测的 Agent 会话
- 在 CI 中用 aar run 执行一次性自动化任务
- 编写 Python 扩展注册自定义工具与 slash 命令

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: A lean, provider-agnostic agent framework with a thin core loop, typed event model, sandboxed tool execution, plugg
> L47: - **Provider-agnostic** — swap between Anthropic, OpenAI, Ollama, Gemini, or any OpenAI-compatible endpoint without
> L50: - **Modular transports** — the same agent runs from CLI, TUI, web API, or embedded in your code

## 星数曲线

```mermaid
xychart-beta
    title "fischerf/aar 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 36 --> 41
    line [37, 39, 40, 40]
```

2026-11-25 37 → 2026-12-24 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d8dfaaa039cd` · [字段定义](../../DATASET.md)*
