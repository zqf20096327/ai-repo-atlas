# bosun-ai/swiftide

⭐ 820 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/bosun-ai/swiftide) · [官网](https://swiftide.rs) · 组织维护

**Rust 开发者构建 LLM 应用与 RAG 流水线的框架**

Rust 语言的 LLM 应用构建框架，提供三部分能力：带工具循环、生命周期钩子与停止条件的 agent harness；强类型的任务图编排层（支持分支扇出、暂停恢复）；流式可组合的索引与查询流水线用于 RAG（加载、转换、嵌入、缓存、存储、检索）。集成按 feature 门控，涵盖多家 LLM 提供商、多种存储后端与数据加载源，支持 MCP 工具箱与 Langfuse 可观测性。通过 cargo add 安装，以 MIT 许可分发，目前为 pre-1.0，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent harness 支持工具循环、生命周期钩子、人工审批与暂停恢复
- 强类型任务图支持分支扇出与类型化 join
- 流式可组合的 RAG 索引/查询流水线，支持混合搜索与重排模式
- feature 门控集成：OpenAI/Anthropic/Gemini/Ollama 等、MCP 工具、Langfuse

## 适用场景

- 在 Rust 项目中搭建带工具调用的 LLM agent
- 构建流式索引与检索问答的 RAG 流水线
- 用类型化任务图编排多个模型调用与领域逻辑
- 通过 MCP 远程工具箱让 agent 访问外部文档库

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L27: Swiftide is an opinionated framework for building LLM applications. It gives you
> L219: |LLM providers|OpenAI and Azure OpenAI, Anthropic, Gemini, OpenRouter, AWS Bedrock Converse API, Groq, Ollama, Das

## 星数曲线

```mermaid
xychart-beta
    title "bosun-ai/swiftide 星数(近 14 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 804 --> 821
    line [805, 806, 805, 806, 805, 807, 808, 813, 814, 815, 817, 819, 820, 820]
```

2026-11-14 805 → 2026-12-13 820（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `481e120c6db9` · [字段定义](../../DATASET.md)*
