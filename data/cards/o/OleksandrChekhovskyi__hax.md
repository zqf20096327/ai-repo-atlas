# OleksandrChekhovskyi/hax

⭐ 1,048 · C · MIT · 推送 2026-12-04 · [GitHub](https://github.com/OleksandrChekhovskyi/hax) · [官网](https://usehax.dev) · 个人维护

**面向终端开发者的极简 C 语言终端编程 Agent**

单个原生 C 二进制构成的终端编程 agent，提供交互 REPL 与一次性 `-p` 模式，支持流式 Markdown 输出、实时工具输出、可审查的传输记录视图（Ctrl+T）与可选 wire protocol 追踪。接入 OpenAI/Anthropic/DeepSeek/OpenRouter 等云端 provider 及 llama.cpp/Ollama 本地运行时，后者可自动发现模型。刻意不内置 MCP 市场、插件运行时、IDE 面板与逐命令权限提示。支持 Linux/macOS/BSD，Windows 经 WSL 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一原生 C 二进制，小依赖集，启动快且仅占数 MB 内存
- llama.cpp/Ollama 本地模型为一等公民，自动发现模型与运行时能力
- 可查看发送与回复的完整记录视图，可选协议级追踪
- 提供 hax-web 网页抓取与 hax-mcp 两个可选 Python 伴生工具

## 适用场景

- 在终端中以本地模型辅助阅读和修改代码
- 对发送给模型的内容做审计与调试
- 在资源受限环境下运行编程 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A minimalist, terminal-native coding agent written in C.**
> L20: - **Broad provider support** — OpenAI (+compatible), Anthropic (+compatible), Codex (via a ChatGPT
> L27: Developers who live in the terminal, run local models, audit what their tools do, package

## 星数曲线

```mermaid
xychart-beta
    title "OleksandrChekhovskyi/hax 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 973 --> 1042
    line [978, 981, 984, 991, 996, 997, 1001, 1003, 1005, 1006, 1008, 1011, 1020, 1021, 1023, 1027, 1030, 1032, 1035, 1037, 1037]
```

2026-11-08 978 → 2026-12-08 1,037（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e0d5b86c8866` · [字段定义](../../DATASET.md)*
