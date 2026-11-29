# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 123 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**面向个人投资者的 DeepSeek 多资产投资顾问 Agent**

基于 DeepSeek tool-calling 的个人投资顾问 Agent，覆盖股票/基金、债券、黄金、加密货币与期货。核心机制为分层设计：按资金规模分档（大众/富裕/高净值），结合 C1–C5 适当性分级，推荐需同时通过优化器与报告两道硬约束校验。量化核心完全确定性（不依赖 LLM 即可运行并可单测），LLM 作为对话接口通过 27 个工具驱动核心。另提供 Streamlit 仪表盘、蒙特卡洛模拟、风险归因与因子自进化等功能。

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

- 27 个 LLM 可调用工具覆盖风险评估、策略分配、宏观/地缘情报融合
- 量化核心确定性可单测，LLM 仅作对话接口
- 资金分层 × 适当性分级双重硬约束门控
- 可选接入 Kairos 量化套件与 factor-forge 因子流水线

## 适用场景

- 生成符合个人风险等级的多资产配置方案
- 对现有持仓做 X-Ray 分析与再平衡交易建议
- 将券商研报中的因子转化为可验证的结构化因子

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: > A DeepSeek tool-calling agent for personal investing across **equities/funds,
> L41: Key principle: **the quant core is fully deterministic** (plans work with no LLM —
> L42: easy to unit-test and generate training data). **The LLM is the conversational

## 星数曲线

```mermaid
xychart-beta
    title "Bruce848647703/Atlas-MultiAsset-Advisor 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 33 --> 131
    line [41, 69, 81, 91, 104, 106, 115, 123]
```

2026-11-08 41 → 2026-11-29 123（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 low · 依据 README sha `ff6c2a1f488c` · [字段定义](../../DATASET.md)*
