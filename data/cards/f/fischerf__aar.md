# fischerf/aar

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/fischerf/aar) · [官网](https://fischerf.github.io/aar/) · 个人维护

**开源命令行编码代理框架，支持多提供商与 IDE 集成**

AAR 是一个 provider 无关的 agent 框架，含精简核心循环、类型化事件模型、沙箱化工具执行、可插拔传输与扩展 API。同一 agent 可运行于 CLI、TUI、HTTP/SSE web API，或通过 ACP 集成到 Zed、VSCode 等编辑器。支持会话持久化（JSONL）、上下文压缩、运行中切换提供商（/model）、推理力度调节（/effort）、子代理与三级自动发现的扩展系统。全本地运行、无遥测，配合 Ollama 本地模型时数据不离开本机。需 Python 3.12.2+，未发布到 PyPI，从 GitHub release 或源码安装。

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

- CLI/TUI/ACP/web API 多种运行模式，会话可保存为 JSONL 并恢复
- Provider 无关：Anthropic、OpenAI、Ollama、Gemini 或任意 OpenAI 兼容端点可互换
- 沙箱化工具执行、审批门控、命令拒绝列表等安全机制
- 子代理机制：嵌套代理继承父级沙箱且能力不超过父级

## 适用场景

- 在终端中通过对话方式完成编码任务
- 将 agent 接入 Zed 或 VSCode 编辑器使用
- 在 CI 中以 one-shot 方式运行自动化任务
- 使用本地 Ollama 模型保持数据不出本机

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: A lean, provider-agnostic agent framework with a thin core loop, typed event model, sandboxed tool execution, plugg
> L47: - **Provider-agnostic** — swap between Anthropic, OpenAI, Ollama, Gemini, or any OpenAI-compatible endpoint without
> L50: - **Modular transports** — the same agent runs from CLI, TUI, web API, or embedded in your code

## 星数曲线

```mermaid
xychart-beta
    title "fischerf/aar 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-16", "2026-12-10"]
    y-axis "stars" 34 --> 38
    line [35, 37, 37]
```

2026-11-11 35 → 2026-12-10 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c44a5263a447` · [字段定义](../../DATASET.md)*
