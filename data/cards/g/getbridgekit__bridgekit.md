# getbridgekit/bridgekit

⭐ 10 · Python · MIT · 推送 2026-09-19 · [GitHub](https://github.com/getbridgekit/bridgekit) · [官网](https://usebridgekit.com) · 组织维护

**给数据科学家的 Jupyter AI 工具集：评审/规划/检索/红队**

面向数据科学家的 Python 库，嵌入现有 Jupyter 工作流，提供六个以函数调用形式使用的工具：分析评审（evaluate）、分析方法规划（plan）、跨历史文档语义检索问答（ask，基于向量数据库与 MiniLM 嵌入）、怀疑式红队质询（redteam）、双模型对比（compare，并行调用并生成综合摘要）与高管摘要生成（summarize）。支持 Anthropic、OpenAI、Gemini、Ollama、OpenRouter 多提供商，按模型名自动检测，所有工具可自定义 system_prompt。需配置所选提供商的 API key；本地 Ollama 无需 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个函数式 AI 工具：评审、规划、文档问答、红队、对比、摘要
- ask 工具基于向量数据库语义检索，支持 txt/md/pdf/docx/pptx/ipynb
- 多提供商支持与按模型名自动检测，compare 可并行运行两个提供商
- 所有工具接受自定义 system_prompt 参数

## 适用场景

- 分析报告提交会议前获得评审反馈
- 对历史分析文档提问检索过往结论
- 分析前让 AI 给出方法规划与常见陷阱
- 以怀疑者视角准备汇报答辩问题

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Data scientists are not being replaced — they're being asked to do more with less context, less time, and more pres
> L78: from bridgekit import evaluate, plan, ask, redteam

## 星数曲线

```mermaid
xychart-beta
    title "getbridgekit/bridgekit 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-06 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `57c1ae9e5280` · [字段定义](../../DATASET.md)*
