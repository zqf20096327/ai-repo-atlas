# Linus-Ma/CryptoPerpML

⭐ 356 · Python · 推送 2026-12-14 · [GitHub](https://github.com/Linus-Ma/CryptoPerpML) · 个人维护

**加密货币永续合约的深度学习 CTA 量化研究与交易系统**

面向 USDT 本位永续合约的深度学习 CTA 系统，覆盖研究、回测、执行与模拟交易全链路：时点数据训练与防泄漏检查、walk-forward 验证、事件驱动回测、组合风险控制与订单恢复。私有部署在 Linux VPS 上运行冻结模型并路由订单至 Binance USD-M Demo；公开版提供离线回放，用 PyTorch 训练分类器并追踪部分成交的记账过程，公开版模型与组合结果为合成数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 时点训练与泄漏检查：隔离观测历史、交易权限与标签可得性
- walk-forward 验证：剔除未成熟标签，按边界历史重新拟合
- 事件驱动回测与三路账目对账，含费用、资金费与滑点
- 公共离线回放无需凭据或行情文件即可运行

## 适用场景

- 研究加密永续合约上费用与资金费对组合收益的影响
- 学习防泄漏的时间序列模型验证与回测工程实现
- 离线复现分类器训练与部分成交的账目追踪

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  Deep Learning–Driven CTA Trading System for Cryptocurrency Perpetual Futures
> L24: **CryptoPerpML** is a deep learning CTA system for USDT-margined perpetual futures. I built it to measure how fees,
> L68: I now check which observations reach the network, how gradients and weights change during training, and which check

## 星数曲线

```mermaid
xychart-beta
    title "Linus-Ma/CryptoPerpML 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-30"]
    y-axis "stars" 63 --> 382
    line [89, 169, 249, 283, 355, 356, 356]
```

2026-12-16 89 → 2026-12-30 356（+267）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `31faa7b0fed7` · [字段定义](../../DATASET.md)*
