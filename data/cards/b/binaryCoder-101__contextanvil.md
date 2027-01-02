# binaryCoder-101/contextanvil

⭐ 4 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/binaryCoder-101/contextanvil) · [官网](https://contextanvil.vercel.app) · 个人维护

**为 LLM 应用按 token 预算组装 prompt 的 Python 库**

ContextAnvil 是构建 LLM 应用 prompt 的 Python 库：接收系统提示、聊天记录、文档与工具定义，对每条内容按问题评分，用贪心背包算法在给定 token 预算内保留、缩短或丢弃条目，并输出逐项决策报告。默认不调用任何语言模型，词匹配打分，输出确定性；嵌入/重排/LLMLingua 为可选扩展。输出为 OpenAI chat 格式，支持 Python 3.11+。限制包括：中文等无空格语言默认打分不适用，部分模型 token 数为估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 贪心背包算法在 token 预算内选择内容组合，输出逐项决策报告
- 默认本地运行、不调用模型，确定性输出便于测试
- 提供 LiteLLM、LangGraph、OpenAI 代理、OpenTelemetry 集成
- 基准测试使用公开数据集 BFCL 与 HotpotQA，可自行复现

## 适用场景

- 长对话或大量工具定义下控制 prompt token 成本
- 为 agent 选择与当前问题相关的工具子集
- 通过代理模式接入不愿改代码的现有 OpenAI 客户端
- 用 OpenTelemetry 追踪每次 prompt 组装过程

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: ContextAnvil is an open-source Python library that builds the prompt for your LLM app. You hand it everything that 
> L28: ContextAnvil sits between your app and the model. For every request it scores each message, document and tool again

## 星数曲线

```mermaid
xychart-beta
    title "binaryCoder-101/contextanvil 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f901bf4b7614` · [字段定义](../../DATASET.md)*
