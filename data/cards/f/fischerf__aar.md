# fischerf/aar

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/fischerf/aar) · [官网](https://fischerf.github.io/aar/) · 个人维护

**面向开发者的可插拔编码 Agent 框架，支持多模型接入与沙箱执行**

AAR 是一个 provider 无关的编码 Agent 框架，提供细核心循环、类型化事件模型、沙箱化工具执行、可插拔传输层与扩展 API。支持 CLI、TUI、HTTP/SSE web API 与 ACP 编辑器集成（Zed、VSCode）多种运行模式；可在 Anthropic、OpenAI、Gemini、Ollama 或任意 OpenAI 兼容端点间切换并保留会话历史。内置审批门控、路径限制与命令拒绝清单，会话以 JSONL 持久化并支持子 Agent、上下文压缩与成本跟踪。需 Python 3.12.2+，未发布到 PyPI，需从 GitHub 安装。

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

- CLI/TUI/web API/ACP 四种运行模式，支持 Zed 与 VSCode 集成
- 运行时可切换 provider（Anthropic/OpenAI/Ollama/Gemini）并保留会话历史
- 沙箱化工具执行、审批门控与 WSL 隔离沙箱模式
- 可插拔扩展系统与三级自动发现机制

## 适用场景

- 在终端或编辑器中通过 Agent 执行编码任务
- 需要本地模型（Ollama）运行且数据不出机器的场景
- 通过扩展 API 注册自定义工具与 slash 命令
- 用子 Agent 将大体积独立任务从主对话上下文中剥离

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: A lean, provider-agnostic agent framework with a thin core loop, typed event model, sandboxed tool execution, plugg
> L47: - **Provider-agnostic** — swap between Anthropic, OpenAI, Ollama, Gemini, or any OpenAI-compatible endpoint without
> L50: - **Modular transports** — the same agent runs from CLI, TUI, web API, or embedded in your code

## 星数曲线

```mermaid
xychart-beta
    title "fischerf/aar 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 36 --> 42
    line [37, 39, 40, 41, 41]
```

2026-11-27 37 → 2026-12-26 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `317752d782d8` · [字段定义](../../DATASET.md)*
