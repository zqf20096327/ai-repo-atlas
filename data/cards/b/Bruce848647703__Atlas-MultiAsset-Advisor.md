# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 212 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**个人投资者的多资产研究与配置顾问 agent，基于 DeepSeek**

面向个人投资的多资产研究配置工具：通过问卷+对话推断投资者适当性等级（C1–C5），在分层的资金规模与适当性双重约束下生成核心-卫星配置方案，提供回测、蒙特卡洛模拟、目标滑翔路径、风险归因与每日简报。量化核心为确定性实现，LLM 仅作为对话接口通过 28 个工具驱动核心；工具调用有参数校验、预算限制与提示注入防护。提供 Streamlit 仪表盘与 FastAPI 接口，输出不构成投资建议。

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

- DeepSeek tool-calling agent 驱动 28 个量化工具
- C1–C5 适当性问卷+对话推断，优化器与报告双重约束校验
- 蒙特卡洛、风险归因、滑翔路径等确定性量化核心（无 LLM 也可运行）
- 可选接入 Kairos 量化套件与 factor-forge 因子工程，缺席时自动降级

## 适用场景

- 生成符合适当性等级的多资产配置方案与图表
- 对现有持仓做 X-Ray 分析、漂移与再平衡建议
- 跑蒙特卡洛模拟检验目标达成概率与回撤风险
- 用自然语言对话查询宏观/地缘/因子情报并调整方案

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 124 --> 240
    line [133, 145, 164, 172, 184, 188, 201, 221, 231, 213, 212, 194, 195, 199, 201, 204, 210, 211, 212, 212]
```

2026-12-01 133 → 2026-12-31 212（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7c2364c1ecbf` · [字段定义](../../DATASET.md)*
