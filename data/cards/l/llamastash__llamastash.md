# llamastash/llamastash

⭐ 311 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/llamastash/llamastash) · [官网](https://llamastash.dev) · 个人维护

**终端原生的本地 LLM 编排器：统一代理运行任意引擎与模型**

一个 Rust 单二进制工具，同时提供 TUI、CLI、按需守护进程与 OpenAI 兼容代理。它统一管理本地推理引擎：默认驱动 llama.cpp 运行 GGUF，实验性支持 vLLM/SGLang 运行 safetensors，并通过 generic 后端接入任意 OpenAI 兼容服务器（Lemonade、FastFlowLM、ds4、gufo、whisper.cpp 等）。负责端口分配、就绪探测、代理路由、模型目录扫描、上下文自动适配等；`llamastash init` 向导可安装 llama-server 并按硬件推荐模型。CLI 附带 Agent Skills 清单供 AI agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制提供 TUI、CLI、守护进程与 OpenAI 兼容代理
- 默认内置 llama.cpp，实验性支持 vLLM/SGLang，generic 后端接入任意 OpenAI 兼容服务器
- 自动扫描 HuggingFace/Ollama/LM Studio 缓存，GGUF 元数据解析与去重
- 附带 Agent Skills 清单，可通过 npx skills 或 Claude Code 插件市场安装

## 适用场景

- 在同一代理 URL 后统一管理多个本地 LLM 引擎与模型
- 不用记各引擎的参数和端口，通过 TUI/CLI 启停模型
- 让 AI agent 通过 CLI 清单管理本地模型

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: A fast TUI **and** CLI with init wizard for running local LLMs. One Rust binary that's a TUI, a CLI, a daemon, and 
> L30: Heavy abstractions (Ollama, LM Studio) hide the engine and tie you to the engines they bundle; running `llama-serve
> L89: Any model, any engine, one proxy URL. Every launch gets the same treatment whatever runs it: a reserved port, a rea

## 星数曲线

```mermaid
xychart-beta
    title "llamastash/llamastash 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 241 --> 317
    line [281, 247, 286, 294, 296, 299, 300, 302, 305, 306, 307, 308, 310, 311, 311]
```

2026-11-02 281 → 2026-12-05 311（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `16f7174f3d6b` · [字段定义](../../DATASET.md)*
