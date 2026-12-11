# taoshidev/vanta-network

⭐ 81 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/taoshidev/vanta-network) · [官网](https://taoshi.io) · 组织维护

**给量化/深度学习交易者的 Bittensor 交易信号激励网络**

Taoshi 开发的 Bittensor 子网代码：矿工运行量化或深度学习交易系统，在市场时段提交做多/做空/平仓信号（覆盖外汇、加密、股票、商品），验证者校验、存储信号并追踪组合收益，按周度 PnL 与罚分设置权重分配奖励。内置淘汰机制：抄袭检测、5% 日内/8% 日终回撤上限、60 天不提交订单即淘汰，淘汰的 hotkey 永久黑名单。安装指南与 CLI 文档在独立页面，本仓库 README 未含安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多资产类别交易信号：外汇、加密、股票、商品
- 抄袭检测与 5%/8% 回撤淘汰机制的风险控制
- 债务制评分系统按周度表现分配奖励
- 附带 vanta CLI（资产类别选择、抵押品与实体管理）

## 适用场景

- 将量化或深度学习交易策略接入 Bittensor 子网竞争奖励
- 通过仪表盘查看主网上顶级交易者的表现指标
- 作为验证者参与信号校验与网络维护

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L34: Bittensor is a mining network, similar to Bitcoin, that includes built-in incentives designed to encourage computer
> L56: Vanta receives signals from quant and deep learning machine learning trading systems to deliver the world's
> L70: Vanta is the most challenging & competitive network in the world. Our miners need to provide futures based signals 

## 星数曲线

```mermaid
xychart-beta
    title "taoshidev/vanta-network 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-11"]
    y-axis "stars" 75 --> 82
    line [77, 76, 77, 78, 80, 81, 81]
```

2026-11-12 77 → 2026-12-11 81（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `98917535171e` · [字段定义](../../DATASET.md)*
