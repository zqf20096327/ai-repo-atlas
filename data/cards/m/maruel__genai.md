# maruel/genai

⭐ 35 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/maruel/genai) · 个人维护

**Go 开发者接入多 provider 的 LLM 统一接口库**

genai 是面向 Go 语言开发者的 LLM 接入库：以统一的 Provider 接口封装 20 余个后端（Anthropic、Gemini、OpenAI、DeepSeek、Ollama、llama.cpp 等），支持流式输出、工具调用、结构化 JSON 序列化、多模态输入输出、实时会话、嵌入、批处理与转录等能力，并提供基于实测的 provider 能力 scoreboard。库附带 txt_to_txt_sync、streaming、citations、websearch 等示例，通过 go run 命令可直接运行示例代码，使用前需设置对应 provider 的 API key。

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

- 统一 Provider 接口覆盖 20+ 云端与本地后端，含 Go 结构体工具调用与 JSON 序列化
- 支持流式输出、实时双向会话、嵌入、批任务与音频转录
- 基于线上实测的 provider 能力 scoreboard 与 HTTP 层录制回放的 smoke testing
- 将 Claude Code、Codex 等 CLI 编码 agent 作为 provider 子进程驱动

## 适用场景

- 在 Go 项目中统一接入多家 LLM 服务并可切换后端
- 让 LLM 通过 Go struct 定义直接调用本地工具函数
- 本地开发时用 Ollama/llama.cpp 作后端运行推理与嵌入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The opinionated high performance professional-grade AI package for Go.
> L13: The scoreboard lists what each provider and model supports, measured on live services.
> L37: - **Coding agents as providers**: Drive the Claude Code, Codex, Pi, OpenCode, Antigravity and DeepSeek Harness

## 星数曲线

```mermaid
xychart-beta
    title "maruel/genai 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-09", "2026-12-20"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-21 33 → 2026-12-20 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4dba9485ca48` · [字段定义](../../DATASET.md)*
