# initial-d/ml-quant-trading

⭐ 118 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/initial-d/ml-quant-trading) · [官网](https://initial-d.github.io/ml-quant-trading/) · 个人维护 · 中文 README

**面向研究者/工程师的 PyTorch 横截面多因子量化研究流水线**

一个可复现的 PyTorch 量化研究栈：覆盖 213 个 mask-aware 因子构建、涨跌停/停牌偏差校正、截面与行业中性化、MLP/Transformer 训练、Markowitz 式组合构建与成本感知回测，并输出 Markdown/JSON 报告。面向学生、研究者、工程师及 agent harness，提供合成数据零配置演示、AkShare/Baostock/yfinance 公共数据路径、Colab 入口与可审计的复现协议。明确声明非实盘交易系统；部分历史验证结果因协议修正未重新验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 213 个 mask-aware PyTorch 因子，含涨跌停/停牌偏差校正协议
- 数据→因子→模型→组合→成本感知回测的端到端路径，100+ 测试
- 四种数据路径：合成数据（零配置）、AkShare、Baostock、yfinance
- System-One 类型化组合决策适配器与 DeepSeek Harness 基准插件

## 适用场景

- 无需私有数据即可在 CPU 笔记本上跑通完整的因子到回测流程
- 用 AkShare 零鉴权数据对 CSI 300 做公开数据验证
- 让编码/量化 agent 在零账户挑战中复现并提交可审计报告
- 扩展因子、模型或回测假设并按复现契约提交证据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **A reproducible PyTorch research stack for cross-sectional factor research:
> L50: data -> masks -> 213 factors -> model scores -> portfolio weights -> cost-aware backtest
> L93: `ml-quant-trading` is a reproducible quant research baseline, not a live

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1a18d3eb4368` · [字段定义](../../DATASET.md)*
