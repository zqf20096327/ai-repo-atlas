# deepnoodle-ai/dive

⭐ 133 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/deepnoodle-ai/dive) · [官网](https://deepnoodle.ai) · 组织维护

**Go 开发者的 AI agent 构建库：多模型接入与工具调用循环**

Go 语言 agent 构建库，提供三层能力：统一接入 8+ LLM 提供商的 LLM 层、运行 generate-call-repeat 循环的 agent 层、以及工具与钩子扩展点。内置 Read/Write/Edit/Grep/Bash 等工具集，支持 MCP 工具、结构化输出、会话持久化、流式响应、钩子拦截（前置/后置生成与工具调用）、运行时类型化提醒机制，以及 markdown 格式的 Skills 扩展。用于构建命令行工具或在后端服务中嵌入 AI 能力；experimental/ 目录下 API 无稳定性保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入 Anthropic、OpenAI、Google、Grok、OpenRouter、Mistral、Ollama 等提供商，均支持工具调用
- agent 循环带 PreGeneration/PostToolUse/Stop 等生命周期钩子拦截点
- 内置文件读写、Grep、Bash、WebFetch 等工具，支持 FuncTool 与 TypedTool 自定义
- Skills 以 markdown 文件形式存放于 .dive/skills/ 等目录并被自动发现

## 适用场景

- 在 Go 后端服务中加入 LLM 调用与 agent 能力
- 构建 agent 驱动的命令行工具
- 通过工作流编排器组合多个 agent 执行流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Dive is a foundational Go library for building AI agents and LLM-powered applications.
> L9: Dive gives you three main things: consistent access to 8+ LLM providers, a
> L26: Use the LLM layer when you want direct access to model capabilities. Use the

## 星数曲线

```mermaid
xychart-beta
    title "deepnoodle-ai/dive 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 131 --> 134
    line [133, 132, 133, 132, 133, 133]
```

2026-11-23 133 → 2026-12-22 133（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aabffca2878b` · [字段定义](../../DATASET.md)*
