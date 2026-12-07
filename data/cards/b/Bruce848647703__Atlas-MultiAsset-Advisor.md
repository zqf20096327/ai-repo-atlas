# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 201 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**面向个人投资者的多资产投研与配置 LLM Agent**

Atlas 以 DeepSeek tool-calling 驱动一个多资产（股票/基金/债券/黄金/加密/期货）投研与配置顾问：先通过问卷与对话推断 C1–C5 适当性等级，再在分层客群约束（大众/富裕/高净值）下生成核心-卫星配置，提供回测、蒙特卡洛、滑行路径、风险归因、每日情报与图表，前端为 Streamlit 仪表盘并附带 FastAPI。量化核心为确定性实现，可在无 LLM 时独立运行；LLM 通过 27 个工具调用驱动核心，并设有参数校验、调用预算与提示注入防护。README 明确声明输出不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 问卷+对话推断 C1–C5 适当性等级，双层约束校验
- 27 个工具的 DeepSeek tool-calling 循环，量化核心可脱离 LLM 确定性运行
- 蒙特卡洛财富路径、目标概率、滑行路径与风险归因
- 工具参数 JSON schema 校验、24 次调用预算与提示注入清洗

## 适用场景

- 生成核心 ETF+卫星个股的多资产配置方案并回测
- 用蒙特卡洛估算理财目标达成概率与所需投入
- 聚合宏观/地缘/因子情报生成每日投研简报
- 对持仓做 X-Ray 分析与再平衡交易建议

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: > A DeepSeek tool-calling agent for personal investing across **equities/funds,
> L39:   (Q&A)      ◄────────► │  DeepSeek harness (tool-calling loop)    │
> L43: Key principle: **the quant core is fully deterministic** (plans work with no LLM —

## 星数曲线

```mermaid
xychart-beta
    title "Bruce848647703/Atlas-MultiAsset-Advisor 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 25 --> 217
    line [41, 69, 81, 91, 104, 106, 115, 123, 133, 145, 164, 172, 184, 188, 201]
```

2026-11-08 41 → 2026-12-07 201（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d03a1c604f40` · [字段定义](../../DATASET.md)*
