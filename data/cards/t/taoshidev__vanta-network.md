# taoshidev/vanta-network

⭐ 81 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/taoshidev/vanta-network) · [官网](https://taoshi.io) · 组织维护

**为交易者提供 Bittensor 子网上的模拟自营交易激励网络**

Vanta Network 是构建于 Bittensor 子网 8 上的去中心化模拟自营交易平台：交易者（miner）通过 Vanta API、CLI 或终端向 1,000+ 市场提交 LONG/SHORT/FLAT 信号，validator 按实时行情定价订单、收取模拟费用与滑点、跟踪回撤并在违规时淘汰账户；奖励按上周 PnL 结算上链。仓库内含网络规则、淘汰机制（抄袭/回撤/不活跃）、hotkey 黑名单策略，安装指南与 CLI 文档以外部链接形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交易者经 API/CLI/终端向 1,000+ 市场提交信号
- validator 定价订单、模拟费用滑点并执行回撤淘汰
- 奖励按周 PnL 结算并支付到链上钱包
- hotkey 淘汰后永久黑名单、重新注册需新热键

## 适用场景

- 用自建深度学习或量化策略在子网上提交交易信号
- 通过 entity API 以自有品牌运营多个交易子账户
- 在公开仪表盘查看顶级交易者表现与指标

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L56: **Decentralized prop trading on Bittensor Subnet 8.** Vanta Network, built by Taoshi, runs simulated
> L101: With this system only the world's best traders & deep learning / quant based trading systems can compete.
> L186: on how to build a deep learning ML based strategy will continue to be discussed in an open manner by team Taoshi t

## 星数曲线

```mermaid
xychart-beta
    title "taoshidev/vanta-network 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-18"]
    y-axis "stars" 75 --> 82
    line [76, 77, 78, 80, 81, 81]
```

2026-11-19 76 → 2026-12-18 81（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `35836949aae0` · [字段定义](../../DATASET.md)*
