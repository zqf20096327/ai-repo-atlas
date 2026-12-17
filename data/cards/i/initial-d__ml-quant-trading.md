# initial-d/ml-quant-trading

⭐ 118 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/initial-d/ml-quant-trading) · [官网](https://initial-d.github.io/ml-quant-trading/) · 个人维护 · 中文 README

**基于 PyTorch 的 A 股多因子量化研究工具库**

实现 Yimin Du 论文中的 mask-first 方法：213 个掩码感知因子（204 个手工因子 + 9 个 Alpha101 公式）、公共数据验证、Markowitz 组合优化与成本感知回测，面向中国 A 股截面研究。快速开始用 pip 安装后一条命令跑合成数据演示，无需 API key 可在 CPU 运行。带统计推断审计（Newey–West、Benjamini–Yekutieli 校正）、walk-forward 重训练 MLP/Transformer 预测，以及与 Qlib/pandas/Polars 的算子基准对比。声明仅用于研究与教育，论文数据面板需单独许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 213 个 mask-first 因子，支持逐因子流式 IC 筛查
- 带 Newey–West 与 Benjamini–Yekutieli 校正的因子显著性审计
- 三种回测记账模式（target_difference/self_financing/constrained）
- 组合决策 adapter 供研究 agent 查询目标权重，不下单

## 适用场景

- 复现论文中的 A 股多因子截面研究流程
- 在自己的 CSV/面板数据上做因子构建与 IC 筛查
- 评估交易成本敏感性对轮动策略的影响
- 用组合决策 adapter 做量化 agent 基准测试

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L164: The demo trains an MLP with
> L116: The engine runs **204 handcrafted factors** and **9 Alpha101 formulas**

## 星数曲线

```mermaid
xychart-beta
    title "initial-d/ml-quant-trading 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-17"]
    y-axis "stars" 108 --> 119
    line [109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 118]
```

2026-11-18 109 → 2026-12-17 118（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7b8ec3f78e60` · [字段定义](../../DATASET.md)*
