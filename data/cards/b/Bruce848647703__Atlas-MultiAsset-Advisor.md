# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 188 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**DeepSeek 驱动的多资产个人投资顾问 agent：风险画像与配置方案**

面向个人投资者的多资产投资顾问 agent，覆盖股票/基金/债券/黄金/加密货币/期货。核心量化部分完全确定性（无需 LLM 也可运行），LLM 作为对话接口通过 27 个工具驱动：问卷加对话推断完成 C1–C5 适当性分级，按分层次约束做配置，融合宏观/地缘/因子情报，支持因子自进化、家族办公室全球布局、蒙特卡洛模拟与风险归因。含工具调用的参数校验、预算限制与提示注入防护。输出不构成持牌投资建议。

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

- 27 个 LLM 工具驱动的确定性量化核心（无 LLM 也可出计划）
- 问卷 + 对话推断的 C1–C5 适当性双门槛约束
- 可选接入 Kairos 量化套件与 factor-forge 因子管线
- 工具流量双向不可信处理：JSON schema 校验、预算上限、提示注入清洗

## 适用场景

- 按资金规模与风险等级生成多资产配置计划
- 对持仓做 X-Ray 分析与再平衡交易建议
- 将券商研报因子转为可执行代码并做 IC 验证
- 蒙特卡洛模拟目标达成概率与压力测试

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: > A DeepSeek tool-calling agent for personal investing across **equities/funds,
> L43: Key principle: **the quant core is fully deterministic** (plans work with no LLM —
> L45: interface**, driving the core through **27 tools**:

## 星数曲线

```mermaid
xychart-beta
    title "Bruce848647703/Atlas-MultiAsset-Advisor 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 27 --> 202
    line [41, 69, 81, 91, 104, 106, 115, 123, 133, 145, 164, 172, 184, 188]
```

2026-11-08 41 → 2026-12-06 188（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `84b3ee4211a3` · [字段定义](../../DATASET.md)*
