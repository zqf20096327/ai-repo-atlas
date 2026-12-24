# skforecast/skforecast-ai

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/skforecast/skforecast-ai) · [官网](https://ai.skforecast.org) · 组织维护 · 中文 README

**基于 skforecast 的时序预测助手：确定性决策+可解释脚本**

构建于 skforecast 之上的 Python 时序预测助手：输入时间序列后自动做数据画像，按确定性规则选择预测器与特征，执行验证并返回预测结果及生成它的独立可运行的 skforecast 脚本。所有决策附带可读规则，相同输入产出相同结果。可选 LLM 层通过 ask() 解释决策、按提示细化计划或生成回测策略，LLM 输出经 Pydantic 校验且不改动结果；另提供 MCP server 供 Claude Code、Cursor 等编码代理作为工具调用。需 Python 3.11+，提供 CLI 与 Colab 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性规则引擎：数据画像、计划、模型比较与可复现输出
- 每次预测附带可独立运行的 skforecast 脚本
- 可选 LLM 层：解释、细化计划、转换回测策略，输出经 Pydantic 校验
- MCP server 将同一条流水线暴露为编码代理的工具

## 适用场景

- 为业务时间序列生成带预测区间的预测及可审计脚本
- 比较多个候选模型配置并对照 seasonal naive 基线排名
- 让编码代理通过自然语言调用预测流水线

## 场景标签

 · 领域:机器学习/时序预测

## 证据(README 行号)

> L13: **The forecasting assistant that shows its work.** Give skforecast-ai a time series: it profiles the data, chooses 
> L108: - **Any provider** through pydantic-ai: OpenAI, Anthropic, Google, Groq, AWS Bedrock, Ollama for local models, or 
> L116: |`profile()`|Inspects the data and recommends a forecaster and an estimator|no|

## 星数曲线

```mermaid
xychart-beta
    title "skforecast/skforecast-ai 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-11-25 52 → 2026-12-24 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eb768cebd6e2` · [字段定义](../../DATASET.md)*
