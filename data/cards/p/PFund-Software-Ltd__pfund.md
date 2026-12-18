# PFund-Software-Ltd/pfund

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/PFund-Software-Ltd/pfund) · [官网](https://pfund.ai) · 组织维护

**面向个人交易者的机器学习算法交易框架**

pfund 是一个 Python 算法交易框架，围绕 Polars 以 DataFrame 为中心组织交易工作流，覆盖向量化回测、事件驱动回测、模拟交易与实盘交易，并提供 TrainEngine 进行超参数调优。框架原生支持在策略中使用机器学习模型，且不绑定具体 ML 框架；策略与模型采用 LEGO 式组合结构。支持股票与加密货币等多类交易场所，回测切换实盘仅需改一行代码。数据工作流由姊妹库 PFeed 承担。README 声明 0.1.0 版本发布前尚未就绪，并注明仅供教育与研究用途。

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

- 支持 tick/秒/分钟等多分辨率数据的向量化与事件驱动回测
- ML-framework agnostic，可使用用户自选的机器学习框架训练模型
- 回测切换实盘只需改动一行代码（BacktestEngine→TradeEngine）
- LEGO 式策略与模型组合，策略可叠加策略、模型可叠加模型

## 适用场景

- 对股票或加密货币策略进行向量化原型验证与事件驱动回测
- 用自己惯用的机器学习框架训练模型并接入交易流程
- 回测通过后以最小改动切换到模拟或实盘交易

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L20:  pfund is an open-source Python algorithmic trading framework
> L36: - [x] Supports machine learning models, features, technical analysis indicators
> L37: - [x] Trains machine learning models using your favorite frameworks, i.e. PFund is **ML-framework agnostic**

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7599a0ae724c` · [字段定义](../../DATASET.md)*
