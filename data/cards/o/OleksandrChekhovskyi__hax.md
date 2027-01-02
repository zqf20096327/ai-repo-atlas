# OleksandrChekhovskyi/hax

⭐ 1,148 · C · MIT · 推送 2026-12-26 · [GitHub](https://github.com/OleksandrChekhovskyi/hax) · [官网](https://usehax.dev) · 个人维护

**终端原生极简编码 Agent：单个 C 二进制接入多种模型**

以单个原生 C 二进制形式提供的终端编码 Agent，设计目标为轻量（数 MB 内存占用、即时启动）。支持流式 Markdown 输出与工具执行展示、Ctrl+T 交互记录查看，REPL 与 -p 一次性模式两种运行方式。接入 OpenAI、Anthropic、OpenRouter、DeepSeek、Codex、llama.cpp、Ollama 等提供商及自定义兼容端点，本地 llama.cpp 模型可自动发现。明确不提供 MCP 市场、插件运行时与 IDE 面板。面向长期在终端工作、运行本地模型、审计工具行为或为发行版打包的开发者。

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

- 单个 C 二进制，即时启动、数 MB 内存占用
- llama.cpp 本地模型自动发现，无需配置块
- OpenAI/Anthropic/OpenRouter/DeepSeek/llama.cpp/Ollama 等多提供商接入
- REPL 与 -p 一次性模式，清晰的 stdout/stderr 分离便于管道组合

## 适用场景

- 在终端里用本地模型跑编码 Agent
- 为发行版打包一个依赖少的编码工具
- 需要查看发给模型的完整请求与回复做审计
- 资源受限环境下运行编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A minimalist, terminal-native coding agent written in C.**
> L20: - **Broad provider support** — OpenAI (+compatible), Anthropic (+compatible), Codex (via a ChatGPT

## 星数曲线

```mermaid
xychart-beta
    title "OleksandrChekhovskyi/hax 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1019 --> 1154
    line [1030, 1032, 1035, 1037, 1048, 1062, 1072, 1076, 1083, 1086, 1090, 1097, 1100, 1106, 1107, 1112, 1119, 1122, 1125, 1127, 1136, 1139, 1143, 1143]
```

2026-12-04 1,030 → 2027-01-02 1,143（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fbb15ddc6a2a` · [字段定义](../../DATASET.md)*
