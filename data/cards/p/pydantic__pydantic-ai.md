# pydantic/pydantic-ai

⭐ 21,725 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/pydantic/pydantic-ai) · [官网](https://pydantic.dev/pydantic-ai) · 组织维护

**Python 开发者的类型化 AI agent SDK：接入各模型构建代理应用**

Pydantic AI 是一个 Python AI SDK，提供类型化的 agent 循环，支持函数工具、结构化输出与依赖注入；同一 agent 可运行于终端、Web 前端、语音会话、持久化工作流引擎等前端。附带 Harness 能力集（记忆、护栏、子代理、规划等）、Pydantic Evals 评测、Graph 控制流，以及基于 OpenTelemetry 的可观测性。安装通过 uv/pip 从 PyPI 完成，内置 'test' 模型可不带 API key 启动。配套商业组件 Logfire 与 Gateway 另行提供。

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

- 类型化端到端：结构化输出、类型化依赖注入与工具签名校验
- 模型以字符串切换，支持故障回退，不锁定单一厂商
- 能力（capability）机制组合工具、指令与设置，可组装成完整 agent
- 十种持久化执行引擎集成（Temporal、DBOS、Prefect 等）

## 适用场景

- 用 Python 构建带类型校验的结构化数据抽取 agent
- 把 agent 部署到后台队列做可恢复的长时任务
- 给 agent 加实时语音或图像生成前端
- 在终端运行 coding agent（Pax TUI）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Pydantic AI** is the Python AI SDK: a typed, extensible agent loop with every model a string swap away, and anoth
> L164: - **Any model, one Python API.** Virtually every model and provider (OpenAI, Anthropic, Google, Bedrock, Azure AI 
> L206: - Pydantic AI: the type-safe AI SDK

## 星数曲线

```mermaid
xychart-beta
    title "pydantic/pydantic-ai 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 21201 --> 21755
    line [21247, 21261, 21278, 21295, 21316, 21328, 21337, 21357, 21388, 21415, 21431, 21436, 21452, 21476, 21503, 21521, 21545, 21548, 21556, 21591, 21623, 21643, 21659, 21671, 21683, 21709]
```

2026-11-17 21,247 → 2026-12-16 21,709（+462）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3e0fd0947b67` · [字段定义](../../DATASET.md)*
