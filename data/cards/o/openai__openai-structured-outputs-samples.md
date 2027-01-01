# openai/openai-structured-outputs-samples

⭐ 690 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/openai/openai-structured-outputs-samples) · 组织维护

**面向开发者的 Structured Outputs Next.js 示例应用集**

OpenAI 官方提供的三个 Next.js 示例应用，演示 Structured Outputs 的两种用法：通过 response format（text.format）让模型返回指定 JSON schema 的数据（简历抽取），以及通过 strict function calling 让模型为应用函数提供参数（Generative UI、对话助手）。三个示例均通过 Responses API 流式返回（store: false）。需要 Node.js 24 LTS 与 OpenAI API key，git clone 后按各示例内的 setup guide 安装依赖运行。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个示例：Resume Extraction、Generative UI、Conversational Assistant
- 演示 response format（text.format）与 strict function calling 两种 schema 用法
- 使用 Zod 定义 response schema，流式返回时展示部分结果
- Generative UI 将工具参数映射为 React 组件渲染

## 适用场景

- 学习如何用 JSON schema 约束模型返回结构化数据
- 为简历抽取类应用参考流式解析与展示方案
- 参考 strict function calling 实现多轮工具调用助手

## 场景标签

`教程课程` `文档解析` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Structured Outputs lets you specify a JSON schema for the data a model returns. These Next.js apps show two ways to 
> L24: 1. Install Node.js 24 LTS and get an OpenAI API key.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-structured-outputs-samples 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 688 --> 691
    line [689, 690, 689, 690, 690]
```

2026-11-14 689 → 2027-01-01 690（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `abf78a018b06` · [字段定义](../../DATASET.md)*
