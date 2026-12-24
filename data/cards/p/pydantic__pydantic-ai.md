# pydantic/pydantic-ai

⭐ 21,915 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pydantic/pydantic-ai) · [官网](https://pydantic.dev/pydantic-ai) · 组织维护

**Python 类型安全 AI Agent SDK：构建与运行多模型 Agent**

Pydantic AI 是一个 Python AI SDK，提供带类型标注的 Agent 循环，模型可通过字符串切换并支持失败回退。同一 Agent 定义可运行于 Web 前端、终端、语音会话、后台队列或 GitHub Actions。通过能力（capability）机制组合工具、指令与模型设置；配套 Harness 提供记忆、子 Agent、持久化等能力，Pydantic Evals 支持对输出与工具调用轨迹评分，Pydantic Graph 提供图式控制流，另含图像生成与 embeddings 接口。安装通过 uv/pip 从 PyPI 进行，无需 API key 即可用内置 'test' 模型开始。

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

- 任一模型通过字符串切换，支持 provider 失败时的回退
- 结构化输出、类型化依赖注入与工具参数校验
- Realtime 语音会话（OpenAI Realtime、Gemini Live、Azure、xAI Grok Voice）
- 十种持久化执行引擎（Temporal、DBOS、Prefect 等）

## 适用场景

- 用类型化 Agent 从文本中提取并校验结构化数据
- 构建可 survives 重启的长时运行多 Agent 工作流
- 把同一个 Agent 接入终端 TUI、Web 聊天或实时语音
- 对 Agent 的最终输出和工具调用轨迹做数据集/线上评测

## 场景标签

`Agent 框架` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Pydantic AI** is the Python AI SDK: a typed, extensible agent loop with every model a string swap away, and anoth
> L164: - **Any model, one Python API.** Virtually every model and provider (OpenAI, Anthropic, Google, Bedrock, Azure AI 

## 星数曲线

```mermaid
xychart-beta
    title "pydantic/pydantic-ai 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21303 --> 21959
    line [21357, 21388, 21415, 21431, 21436, 21452, 21476, 21503, 21521, 21545, 21548, 21556, 21591, 21623, 21643, 21659, 21671, 21683, 21709, 21725, 21754, 21781, 21799, 21817, 21855, 21873, 21905]
```

2026-11-25 21,357 → 2026-12-24 21,905（+548）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `956c7026b47b` · [字段定义](../../DATASET.md)*
