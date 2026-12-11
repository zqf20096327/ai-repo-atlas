# langchain-ai/langsmith-python

⭐ 34 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/langchain-ai/langsmith-python) · 组织维护

**为 LLM/Agent 开发者提供追踪与评测的 Python SDK**

LangSmith 平台的 Python 客户端 SDK，用于记录 LLM 应用与 Agent 的调用链路、在 UI 中查看嵌套 trace、将运行记录转换为数据集并对运行打分评测。通过 @traceable 装饰器、RunTree 或环境变量接入，支持与 LangChain 无缝集成，也提供 wrap_openai 包装器独立使用。包含由 Stainless 维护的生成式 REST 客户端（同步/异步），支持 SSE 流式、自动分页与错误重试；附 pytest 插件以测试用例形式定义数据集与评估。MIT 许可。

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

- @traceable 装饰器与 wrap_openai 包装器记录 LLM 调用链路
- 运行记录可转换为数据集并记录反馈评分
- pytest 插件随 SDK 安装并默认启用
- 生成的 REST 客户端支持异步、aiohttp 后端、流式与自动重试

## 适用场景

- 调试和原型阶段记录 LLM/Agent 调用 trace
- 对语言模型与智能体运行基准评测并持续改进
- 用 pytest 编写数据集与评估测试用例
- 在不依赖 LangChain 的应用中独立接入追踪

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: This package contains the Python client for interacting with the LangSmith platform.
> L27: LangSmith helps you and your team develop and evaluate language models and intelligent agents. It is compatible wit

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-python 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 22 --> 35
    line [23, 24, 25, 26, 27, 28, 29, 30, 33, 34, 34]
```

2026-11-12 23 → 2026-12-11 34（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9a94d0d549c3` · [字段定义](../../DATASET.md)*
