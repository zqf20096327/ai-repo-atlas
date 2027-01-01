# oorestisime/type-o

⭐ 7 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/oorestisime/type-o) · 个人维护

**Blood 语言的 AI 模型调用库：一套接口覆盖多家提供商**

用 Blood 语言编写的库，通过统一接口调用不同提供商的 AI 模型，提供工具调用（以 enum 声明、编译器强制处理）、流式输出、并行工具执行、可序列化的会话保存、类型化结构化回答、图片与 PDF 输入、内置 web search、成本/缓存与超时控制，以及本地 MCP 服务器工具接入。面向 Blood 语言开发者。状态为 early：Anthropic、OpenAI 与本地 Qwen3 经过真实对话测试，其余提供商按测试程度标注；依赖 Blood 的 pre-alpha TLS 传输 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 enum 声明工具集，编译器保证全部处理，支持并行执行
- ask 返回自定义类型的结构化回答，不匹配时报 WrongShape
- 会话可 JSON 序列化保存并在重启后恢复
- 以 Vercel AI SDK 为对照做流回放测试（880,122 种切分）

## 适用场景

- 在 Blood 程序中统一接入 Claude/GPT/Gemini 等模型
- 构建带工具调用与类型化输出的本地 research agent
- 通过 ai.Model.at 接入 OpenAI 兼容格式的本地或托管服务器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Type O is the universal donor: the blood type that works with everyone. This is a library for calling
> L8: AI models from Blood, with one interface over different providers.
> L198: ### Providers

## 星数曲线

```mermaid
xychart-beta
    title "oorestisime/type-o 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-12-27 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8684358ef663` · [字段定义](../../DATASET.md)*
