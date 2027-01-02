# Tarikh792/Vyrex

⭐ 3 · Python · 推送 2026-11-19 · [GitHub](https://github.com/Tarikh792/Vyrex) · 个人维护

**用自然语言完成网络研究与计算的工具调用 AI Agent 应用**

基于 Python、Streamlit 与 Groq API 构建的工具调用型 Agent 应用：将自然语言请求转为可执行结果，通过自定义 function calling 循环自动选择工具，使用 DDGS 搜索网页并给出带来源 URL 的结构化摘要，另支持可执行 Python 函数实现的算术计算。提供会话历史、活动事件追踪、Markdown 报告导出与最大步数控制。部署需 Groq API key，依赖外部搜索服务可用性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无高层 Agent 框架的自定义 tool-calling 执行循环
- DuckDuckGo 兼容搜索与带来源 URL 的研究摘要
- 工具白名单、参数校验与最大轮次限制的执行控制
- Streamlit 界面提供活动追踪与 Markdown 报告导出

## 适用场景

- 用自然语言检索 AI 工程等领域趋势并获取来源链接
- 让 Agent 代为执行算术计算
- 把对话内容导出为 Markdown 研究报告

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A tool-using AI agent that turns natural-language requests into actionable results.**
> L5: Vyrex is an AI-powered research and productivity application built with Python, Streamlit, and Groq. Unlike a tradit
> L42: |LLM Inference|Groq API|

## 星数曲线

```mermaid
xychart-beta
    title "Tarikh792/Vyrex 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a571d1fa5a48` · [字段定义](../../DATASET.md)*
