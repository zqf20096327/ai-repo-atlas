# Hazrat-Ali9/StudyMate-AI-LangChain-Chatbot

⭐ 66 · Python · 推送 2026-12-21 · [GitHub](https://github.com/Hazrat-Ali9/StudyMate-AI-LangChain-Chatbot) · [官网](https://github.com/Hazrat-Ali9/StudyMate-AI-LangChain-Chatbot) · 个人维护

**基于 LangChain 与 Streamlit 的学习问答聊天机器人**

使用 Streamlit 与 LangChain Expression Language 构建的教育问答应用：通过 RunnableBranch 按关键词规则将问题路由到编程、数学或通用管线，RunnableParallel 并发生成详细回答、摘要与关键词，输出经 Pydantic schema 严格校验的结构化结果并在 UI 中展示与可展开 JSON 查看。聊天模型经 .env 配置 Groq API key，Python 3.10+ 从源码克隆安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RunnableBranch 按关键词规则路由编程/数学/通用三条管线
- RunnableParallel 并发产出回答、摘要与关键词
- Pydantic json_schema 严格结构化输出与二次校验
- Streamlit 聊天界面并保存会话历史

## 适用场景

- 向 AI 助手提问编程或数学问题并获得分步解答
- 学习时同时获取回答、摘要与关键词
- 作为 LangChain LCEL 管线的入门示例项目运行

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: StudyMate AI is a beginner-friendly chatbot built with Streamlit and the latest
> L13: - Programming, mathematics, and general routes with `RunnableBranch`
> L14: - Concurrent answer, summary, and keyword pipelines with `RunnableParallel`

## 星数曲线

```mermaid
xychart-beta
    title "Hazrat-Ali9/StudyMate-AI-LangChain-Chatbot 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 21 --> 70
    line [25, 26, 30, 31, 32, 33, 34, 49, 51, 57, 58, 60, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-24 25 → 2026-12-23 66（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bf0e566296f4` · [字段定义](../../DATASET.md)*
