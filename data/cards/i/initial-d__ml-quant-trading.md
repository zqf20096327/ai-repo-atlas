# initial-d/ml-quant-trading

⭐ 118 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/initial-d/ml-quant-trading) · [官网](https://initial-d.github.io/ml-quant-trading/) · 个人维护 · 中文 README

**给量化研究者复现 A 股横截面因子研究与回测的 PyTorch 基线**

可复现的横截面因子研究流水线：从数据（合成/AkShare/Baostock/yfinance）、涨跌停掩码协议、213 个因子，到 MLP/Transformer 打分、Markowitz 组合构建、成本感知回测与 Markdown/JSON 报告。面向学生、研究者、工程师与 agent 基准测试，不含实盘执行系统。强调可审计性：保存失败运行、成本、换手率与负面结果，提供 Colab、私有评估清单与可复现契约。v0.4.1 修正了涨跌停掩码与停牌收益率口径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 213 个 mask-aware PyTorch 因子与涨跌停/停牌偏差修正协议
- 数据→因子→打分→组合→成本感知回测的一条端到端路径
- Typed 组合决策适配器（asset_action/target_weight/trade_allowed 等）
- DeepSeek Harness 可选基准插件与 Agent 量化基准挑战

## 适用场景

- 在没有私有数据的情况下复现 A 股多因子研究流程
- 为编码/量化 agent 提供可审计的基准任务
- 对策略做资本规模敏感性与成本感知再平衡分析

## 场景标签

`金融量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A reproducible PyTorch research stack for cross-sectional factor research:
> L93: `ml-quant-trading` is a reproducible quant research baseline, not a live
> L148: |Test a coding or quant agent|Agent Quant Benchmark Challenge|A zero-account challenge for agent reproducibility, 

## 星数曲线

```mermaid
xychart-beta
    title "initial-d/ml-quant-trading 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 95 --> 120
    line [97, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 118]
```

2026-11-07 97 → 2026-12-07 118（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e6b4dcf0f6e2` · [字段定义](../../DATASET.md)*
