# pydantic/pydantic-ai

⭐ 21,556 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pydantic/pydantic-ai) · [官网](https://pydantic.dev/pydantic-ai) · 组织维护

**Python AI Agent SDK：为开发者提供类型安全的模型接入与 Agent 构建**

Pydantic AI 定位为 Python AI SDK，提供类型化的 Agent 循环，模型通过字符串切换并支持失败回退。同一 Agent 可运行于 Web 前端、终端、语音通话、后台队列或 GitHub Actions。核心机制包括结构化输出、类型化依赖注入与工具、capability 组合单元，以及 Harness 能力库（记忆、护栏、子 Agent、持久化）。配套 Pydantic Evals 评测、Pydantic Graph 类型化控制流、Logfire 可观测与 Gateway 统一密钥。通过 uv 安装，内置 'test' 模型可无 API key 起步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,475 位贡献者
- 涨星:近 1 天 **+25**(自 20261016 起算)
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 任意模型一套 Python API，字符串切换并内置回退
- 端到端类型化：结构化输出、依赖注入与工具参数校验
- capability 单元组合工具、指令、钩子与模型设置
- 十种持久化执行引擎支持长时间运行的 Agent

## 适用场景

- 构建需要类型校验的结构化数据提取 Agent
- 在终端运行完整的编码 Agent（Pax TUI）
- 将同一 Agent 接入实时语音会话
- 在 Temporal 等引擎上运行可恢复的后台 Agent 工作流

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Pydantic AI** is the Python AI SDK: a typed, extensible agent loop with every model a string swap away, and anoth
> L158: - **Any model, one Python API.** Virtually every model and provider (OpenAI, Anthropic, Google, Bedrock, Azure AI 
> L164: - **Batteries, composably.** One primitive, the capability, bundles tools, instructions, hooks, and model settings

## 星数曲线

```mermaid
xychart-beta
    title "pydantic/pydantic-ai 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 21043 --> 21602
    line [21089, 21125, 21145, 21173, 21194, 21209, 21224, 21247, 21261, 21278, 21295, 21316, 21328, 21337, 21357, 21388, 21415, 21431, 21436, 21452, 21476, 21503, 21521, 21545, 21548, 21556, 21556]
```

2026-11-08 21,089 → 2026-12-08 21,556（+467）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8c6a88431ee2` · [字段定义](../../DATASET.md)*
