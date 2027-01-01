# pgen0x/azimuth

⭐ 18 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/pgen0x/azimuth) · 个人维护

**给 AI 交易代理筛池子的 Solana/Robinhood 链流动性信号守护进程**

Go 编写的守护进程，持续轮询 Meteora 池发现 API 与 GeckoTerminal/Uniswap GraphQL 网关，对集中流动性池做多层质量过滤（TVL、fee/TVL、持仓集中度、mint/freeze 权限等），将每轮全部通过筛选的池以 HMAC 签名 webhook 批量推送给 Hermes AI 代理排序并部署，另带 0-100 Degen Score 评分、对手代币检测与按池记录盈亏的权重学习回路。Solana 路径含自动出入场，Robinhood Chain 路径默认关闭退出循环；默认 DRY_RUN，转为实盘需交互输入确认短语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连续池发现 + 批量 HMAC 签名 webhook 推送，供 AI 代理整批排序
- 四条 Solana 筛选模式与四条 Robinhood Chain 模式，独立阈值与仓位预算
- 0-100 Degen Score 与 conviction floor、PVP 同名代币对手检测
- 部署快照与平仓日志驱动的 darwinian 信号权重重算学习回路

## 适用场景

- 在 Meteora DLMM 上让 AI 代理代管集中流动性仓位
- 对 Solana 新池按风险门槛做自动筛选与信号推送
- 为 Uniswap v3/v4 部署准备经 token-audit 过滤的候选池

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Azimuth** is a Go daemon that watches concentrated-liquidity pools across two
> L93: - **One install script** — wires the skill, webhook subscription, and
> L171: Solana RPC with a live read-only test; entry route (deterministic, or Hermes AI

## 星数曲线

```mermaid
xychart-beta
    title "pgen0x/azimuth 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-12-02 19 → 2027-01-01 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9c05524908e0` · [字段定义](../../DATASET.md)*
