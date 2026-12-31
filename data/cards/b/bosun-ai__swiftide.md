# bosun-ai/swiftide

⭐ 825 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bosun-ai/swiftide) · [官网](https://swiftide.rs) · 组织维护

**Rust 开发者构建 LLM 应用（agent/任务图/RAG）的框架**

Swiftide 是一个用 Rust 编写 LLM 应用的框架，包含三个核心部分：agent harness（模型调用、工具循环、生命周期钩子、停止条件、人工审批）、带类型的任务图编排层（Typed TaskNode、扇出/汇合、暂停恢复），以及流式可组合的 RAG 索引与查询流水线（加载、分块、嵌入、缓存、存储、检索、重排、评估）。集成按 feature 门控，通过 cargo 添加依赖，工具可来自本地 Rust 函数或 MCP 服务器。默认依赖保持精简，按需启用集成功能。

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

- agent harness：工具循环、生命周期钩子、人工审批、暂停恢复
- 强类型任务图编排，支持扇出/汇合与类型化交接
- 流式可组合的 RAG 索引与查询流水线
- MCP 客户端集成（stdio 与 Streamable HTTP）

## 适用场景

- 用 Rust 构建 agent 应用与工具调用循环
- 搭建 RAG 索引/检索问答流水线
- 编排带类型约束的多步骤 LLM 任务图
- 接入 MCP 服务器为 agent 扩展工具

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L27: Swiftide is an opinionated framework for building LLM applications. It gives you
> L284: |LLM providers|OpenAI and Azure OpenAI, Anthropic, Gemini, OpenRouter, AWS Bedrock Converse API, Groq, Ollama, Das

## 星数曲线

```mermaid
xychart-beta
    title "bosun-ai/swiftide 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 806 --> 826
    line [807, 808, 813, 814, 815, 817, 819, 820, 821, 822, 823, 824, 825, 825]
```

2026-12-02 807 → 2026-12-31 825（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `5322568f503e` · [字段定义](../../DATASET.md)*
