# PFund-Software-Ltd/pfund

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.ai) · 组织维护

**面向交易者的算法交易框架：回测→训练→实盘→监控**

pfund 是基于 Polars 的 Python 算法交易框架，覆盖向量化和事件驱动回测、模拟交易、实盘交易与机器学习训练工作流。核心机制包括 dataframe 为中心的交易流程、ML-framework agnostic 的模型训练（可用用户自选的框架）、LEGO 式策略与模型组合，以及改一行代码即可从回测切换到实盘。README 明确声明库尚未就绪（等待 0.1.0 版本发布），且仅供教育与研究用途，实盘使用风险自担。数据工作由姊妹库 PFeed 承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持向量化和事件驱动回测，覆盖 tick/秒/分钟等多分辨率数据
- ML-framework agnostic：用自选框架训练机器学习模型
- 改一行代码（BacktestEngine→TradeEngine）切换回测与实盘
- LEGO 式策略/模型组合：策略可嵌套策略、模型可嵌套模型

## 适用场景

- 对股票和加密货币策略做向量化原型回测与事件驱动回测
- 在 TradFi/CeFi/DeFi 交易场所接入实盘交易
- 为交易策略做参数训练与超参数调优
- 把机器学习模型直接嵌入交易策略流程

## 场景标签

`金融量化` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L31: PFund (/piː fʌnd/), which stands for "**Personal Fund**", is an **algo-trading framework** designed for using **mac
> L36: - [x] Supports machine learning models, features, technical analysis indicators

## 星数曲线

```mermaid
xychart-beta
    title "PFund-Software-Ltd/pfund 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-17", "2026-12-18"]
    y-axis "stars" 68 --> 71
    line [69, 70, 69]
```

2026-11-19 69 → 2026-12-18 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `5e9619d37f3b` · [字段定义](../../DATASET.md)*
