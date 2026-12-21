# pgen0x/azimuth

⭐ 19 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/pgen0x/azimuth) · 个人维护

**为 AI 交易代理筛选 Solana/Robinhood Chain 流动性池的信号守护进程**

Go 守护进程，持续轮询 Meteora DLMM 与 Uniswap v3/v4 的流动性池发现 API，经多层风险门槛筛选后，以 HMAC 签名的 webhook 把整批候选池交给基于 Hermes 的 AI 交易代理排名与部署。提供四种 Solana 筛选模式与四种 Robinhood Chain 模式、0–100 信念评分、PVP 同名代币检测、部署结果的达尔文式权重学习回路，以及配套 dlmm_monitor.py 退出管理脚本与只读仪表盘。需自行部署 Hermes 代理与受资金的钱包，默认 DRY_RUN，操作真实资金。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持续轮询池发现 API 并批量 HMAC 签名信号，非定时快照
- 四种 Solana 与四种 Robinhood Chain 筛选模式，独立阈值与仓位预算
- 部署/平仓日志构成学习回路，动态调整信号权重
- 内置 DRY_RUN 安全门与 doctor 诊断命令

## 适用场景

- 为 Meteora DLMM 自动筛选并入场 LP 池
- 让 Hermes AI 代理在整批候选池中排名选优
- Robinhood Chain 上 Uniswap v3/v4 池的信号筛选与监控

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: # Azimuth — Concentrated-Liquidity Pool Signal Daemon for AI Agents
> L15: and hands an **AI trading agent** (built on

## 星数曲线

```mermaid
xychart-beta
    title "pgen0x/azimuth 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-22 18 → 2026-12-21 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4cde605ede10` · [字段定义](../../DATASET.md)*
