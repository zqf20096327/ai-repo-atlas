# bosun-ai/swiftide

⭐ 825 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/bosun-ai/swiftide) · [官网](https://swiftide.rs) · 组织维护

**Rust 开发者构建 LLM 应用与 RAG 的框架**

Swiftide 是一个以 Rust 编写的 LLM 应用构建框架，提供三部分核心原语：agent harness（模型调用、工具循环、生命周期钩子、停止条件、人工审批）、强类型任务图编排（分支并行、暂停恢复），以及流式可组合的索引/查询 RAG 管线。集成以 feature 门控，覆盖多种 LLM 提供商、向量存储后端、数据加载与可观测性。通过 cargo 按 crate 与 feature 安装；本地 MCP 示例需 Node.js 24+ 与 npm。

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

## 能力要点

- agent harness 支持 Rust 函数工具、MCP 工具、人工审批与暂停恢复
- 强类型任务图：分支并行、join、暂停/恢复/重置
- 流式可组合 RAG 索引与查询管线，支持混合搜索与重排序模式
- 集成 feature 门控：多 LLM 提供商、Qdrant/Redis/LanceDB/PgVector 等存储后端

## 适用场景

- 在 Rust 项目中构建带工具调用与审批流的 agent
- 搭建流式数据索引与检索问答的 RAG 管线
- 将 agent 编排为强类型的任务图自动化流程

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L27: Swiftide is an opinionated framework for building LLM applications. It gives you
> L284: |LLM providers|OpenAI and Azure OpenAI, Anthropic, Gemini, OpenRouter, AWS Bedrock Converse API, Groq, Ollama, Das
> L263: Swiftide includes first-class indexing and querying pipelines for retrieval-augmented generation.

## 星数曲线

```mermaid
xychart-beta
    title "bosun-ai/swiftide 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 807 --> 826
    line [808, 813, 814, 815, 817, 819, 820, 821, 822, 823, 824, 825, 825]
```

2026-12-03 808 → 2027-01-01 825（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `2ccc97b15cc5` · [字段定义](../../DATASET.md)*
