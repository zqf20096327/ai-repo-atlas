# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 201 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**面向个人投资者的多资产投研配置 agent（DeepSeek 工具调用）**

Atlas 是一个面向个人投资者的多资产研究与配置 agent，覆盖股票/基金、债券、黄金、加密货币与期货。核心量化部分为确定性实现，无需 LLM 也可生成计划；LLM（DeepSeek）通过 27 个工具作为对话接口，完成 C1–C5 适当性评级问卷推断、核心—卫星配置、回测、蒙特卡洛模拟、滑行路径与每日简报。前端提供 Streamlit 仪表盘与 FastAPI 服务，并内置工具调用校验与预算等安全边界。README 声明输出不构成持牌投资建议。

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

- DeepSeek 工具调用循环驱动 27 个量化工具，量化核心确定性可单测
- C1–C5 适当性分层双重闸门（优化器硬约束 + 报告层复核）
- 蒙特卡洛财富路径模拟、滑行路径与风险/因子归因
- 可选集成 Kairos 量化套件与 factor-forge 因子流水线

## 适用场景

- 根据问卷与对话生成符合适当性等级的多资产配置计划
- 对持仓做 X-Ray 分析与再平衡交易建议
- 用蒙特卡洛和情景压力测试检验理财目标达成概率

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: > A DeepSeek tool-calling agent for personal investing across **equities/funds,
> L44: Key principle: **the quant core is fully deterministic** (plans work with no LLM —
> L46: interface**, driving the core through **27 tools**:

## 星数曲线

```mermaid
xychart-beta
    title "Bruce848647703/Atlas-MultiAsset-Advisor 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 25 --> 217
    line [41, 69, 81, 91, 104, 106, 115, 123, 133, 145, 164, 172, 184, 188, 201, 201]
```

2026-11-08 41 → 2026-12-08 201（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f7485484ee81` · [字段定义](../../DATASET.md)*
