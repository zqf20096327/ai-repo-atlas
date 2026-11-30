# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 133 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**面向个人投资者的多资产投资顾问 agent，驱动量化配置**

覆盖股票/基金/债券/黄金/加密货币/期货的个人投资工具：通过问卷加对话推断完成 C1–C5 适当性分级，在分层客户分群与适当性双重约束下生成配置方案，融合宏观/地缘/因子情报，提供 27 个工具的 tool-calling 循环。量化核心完全确定性，可在无 LLM 下运行并做单元测试；LLM 仅作为对话界面。量化核不含投资建议，输出声明不构成持牌投资建议。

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

- 27 个工具的 DeepSeek tool-calling 循环，量化核心确定性可脱离 LLM 运行
- 客户分群×适当性等级双重约束门控，配置方案在优化器与报告层双检
- 因子自进化库（KB 导入+实证 IC 学习）与约 30 位传奇分析师观点 Council
- Kairos 量化套件与 factor-forge 可选集成，缺省仓库时行为不变

## 适用场景

- 为自己做多资产配置并获得适当性约束下的投资计划
- 把券商研报中的因子定义转成可执行代码并做 IC 验证
- 模拟家庭办公室式的全球账户布局（在岸/跨境/离岸打分）

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: > A DeepSeek tool-calling agent for personal investing across **equities/funds,
> L41: Key principle: **the quant core is fully deterministic** (plans work with no LLM —

## 星数曲线

```mermaid
xychart-beta
    title "Bruce848647703/Atlas-MultiAsset-Advisor 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 32 --> 142
    line [41, 69, 81, 91, 104, 106, 115, 123, 133]
```

2026-11-08 41 → 2026-11-30 133（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2b3109a65998` · [字段定义](../../DATASET.md)*
