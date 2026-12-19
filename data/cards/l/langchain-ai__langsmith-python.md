# langchain-ai/langsmith-python

⭐ 39 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/langchain-ai/langsmith-python) · 组织维护

**面向 LLM/Agent 开发者的 LangSmith 平台 Python SDK**

LangSmith 平台的 Python 客户端 SDK：通过 @traceable 装饰器、wrap_openai 包装器或环境变量记录 LLM 应用的调用链路（trace），支持将已有运行记录转为数据集、对运行打分生成反馈，并提供 pytest 插件把数据集与评测定义为测试用例。可脱离 LangChain 独立使用，也可与 LangChain 无缝集成；另含由 Stainless 维护的生成式 REST 客户端（同步/异步），支持 SSE 流式、自动分页与自动重试。使用需注册 LangSmith 账号并配置 API key。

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
- 将运行记录转换为数据集并对运行打分生成反馈
- pytest 插件以测试用例形式定义数据集与评测（随 SDK 默认启用）
- 内置同步/异步 REST 客户端，支持流式、分页与自动重试

## 适用场景

- 调试和原型阶段记录 Agent/Chain 的完整调用 trace
- 对 LLM 应用做基准评测并基于收集的数据持续改进
- 用 pytest 把数据集和评测纳入测试流程

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: This package contains the Python client for interacting with the LangSmith platform.
> L27: LangSmith helps you and your team develop and evaluate language models and intelligent agents. It is compatible wit

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-python 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 25 --> 40
    line [26, 27, 28, 29, 30, 33, 34, 35, 39, 39]
```

2026-11-20 26 → 2026-12-19 39（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9050f565cb90` · [字段定义](../../DATASET.md)*
