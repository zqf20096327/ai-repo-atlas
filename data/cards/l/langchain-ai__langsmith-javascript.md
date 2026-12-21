# langchain-ai/langsmith-javascript

⭐ 24 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/langchain-ai/langsmith-javascript) · 组织维护

**开发者与 LLM 应用追踪、评测的 LangSmith TypeScript 客户端**

LangSmith 平台的 TypeScript 客户端 SDK，用于与该平台交互：记录 LLM 应用与 Agent 的运行轨迹（traces）、创建数据集并对运行做评估。支持与 LangChain 库原生集成（环境变量即自动上报），也提供 RunTree、`traceable`、`wrapOpenAI`、`wrapSDK` 等方式在不依赖 LangChain 的自有框架或任意 SDK 中埋点。包内还含由 Stainless 维护的生成式 REST 客户端，提供 SSE 流式响应、自动重试、超时配置、自动分页与原始 Response 访问。需注册 LangSmith 账号并配置 API key 才能使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `traceable`/`wrapOpenAI`/`wrapSDK` 包装器可为任意函数与 SDK 添加追踪
- 与 LangChain 集成：设置环境变量即可自动记录 traces
- RunTree 结构可在不依赖 LangChain 的框架中手动记录轨迹
- 内置 REST 客户端支持 SSE 流式、自动重试（默认 2 次）、超时与自动分页

## 适用场景

- 为 LLM 应用和 Agent 记录调用轨迹以便调试
- 将已有运行转换为数据集并执行评估
- 在不使用 LangChain 的自有框架中埋点上报 traces

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: This package contains the TypeScript client for interacting with the LangSmith platform.
> L14: LangSmith helps you and your team develop and evaluate language models and intelligent agents. It is compatible wit
> L229: ## Evaluation

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-javascript 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-10", "2026-12-18", "2026-12-21"]
    y-axis "stars" 19 --> 25
    line [20, 22, 23, 24, 24]
```

2026-11-22 20 → 2026-12-21 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `46f75989fa56` · [字段定义](../../DATASET.md)*
