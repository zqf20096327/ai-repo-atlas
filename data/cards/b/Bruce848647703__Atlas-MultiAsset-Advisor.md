# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 210 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**面向个人投资者的多资产投研与配置 DeepSeek Agent**

以 DeepSeek 工具调用 Agent 为对话界面、量化核心完全确定性的多资产投研系统：通过问卷与对话推断 C1–C5 适当性等级，在硬约束下生成 ETF 核心+A 股个股卫星配置方案，提供 28 个工具覆盖回测、蒙特卡洛模拟、滑行路径、风险归因、因子库与每日简报，前端为 Streamlit 仪表盘并提供 FastAPI 接口。输出声明不构成投资建议，可选集成兄弟项目 Kairos 与 factor-forge。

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

- 28 个 LLM 工具驱动确定性量化核心（无 LLM 也可运行）
- C1–C5 适当性双门槛校验（优化器层+报告层）
- 回测、蒙特卡洛财富路径、风险归因与目标滑行路径
- 双向工具流量安全边界：参数校验、调用预算、提示注入清洗

## 适用场景

- 按资金分层与适当性等级生成多资产配置方案
- 对持仓做 X-Ray 分析、漂移与再平衡交易建议
- 用蒙特卡洛模拟估算目标达成概率与回撤压力
- 从券商研报文本锻造因子并做截面打分

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: > A DeepSeek tool-calling agent for personal investing across **equities/funds,
> L44: Key principle: **the quant core is fully deterministic** (plans work with no LLM —
> L45: easy to unit-test and generate training data). **The LLM is the conversational

## 星数曲线

```mermaid
xychart-beta
    title "Bruce848647703/Atlas-MultiAsset-Advisor 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 94 --> 243
    line [106, 115, 123, 133, 145, 164, 172, 184, 188, 201, 221, 231, 213, 212, 194, 195, 199, 201, 204, 210]
```

2026-11-27 106 → 2026-12-26 210（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `60878326e553` · [字段定义](../../DATASET.md)*
