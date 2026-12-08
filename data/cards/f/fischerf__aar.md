# fischerf/aar

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/fischerf/aar) · [官网](https://fischerf.github.io/aar/) · 个人维护

**开源编码代理框架：本地/多提供商运行 CLI/TUI/IDE 中的 agent**

AAR 是一个自称 provider-agnostic 的 Python agent 框架，采用细核心循环、类型化事件模型、沙箱化工具执行与可插拔传输。提供 CLI、TUI、HTTP/SSE web API 与 ACP 模式，可接入 Zed、VSCode 等编辑器；支持会话持久化（JSONL）、上下文压缩、子代理、扩展系统与 MCP 工具桥接。可在本地通过 Ollama 全本地运行、无遥测，面向需要在终端或 IDE 中运行编码/自动化 agent 的开发者。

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

- 多种运行模式：aar run/chat/tui/serve/acp（CLI、TUI、web API、IDE 集成）
- 运行时切换提供商（Anthropic/OpenAI/Ollama/Gemini/OpenAI 兼容端点）与推理力度调节
- 子代理机制：嵌套 agent 继承父级沙箱且能力受限
- 可插拔扩展系统（三级自动发现）与 MCP 服务器工具桥接

## 适用场景

- 在终端或 Zed/VSCode 中以对话方式让 agent 执行编码任务
- 通过 Ollama 本地模型在离线/隐私敏感环境运行 agent
- 在 CI 中以一次性命令运行自动化 agent 任务
- 编写 Python 扩展为 agent 添加自定义工具与斜杠命令

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: A lean, provider-agnostic agent framework with a thin core loop, typed event model, sandboxed tool execution, plugg
> L57: - **Provider-agnostic** — swap between Anthropic, OpenAI, Ollama, Gemini, or any OpenAI-compatible endpoint without
> L60: - **Modular transports** — the same agent runs from CLI, TUI, web API, or embedded in your code

## 星数曲线

```mermaid
xychart-beta
    title "fischerf/aar 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-12-08"]
    y-axis "stars" 34 --> 38
    line [35, 37, 37]
```

2026-11-08 35 → 2026-12-08 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `107f2897ea6e` · [字段定义](../../DATASET.md)*
