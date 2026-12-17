# bigmacman1129/crypto-ai-trading-bot

⭐ 204 · JavaScript · 推送 2026-12-11 · [GitHub](https://github.com/bigmacman1129/crypto-ai-trading-bot) · 个人维护

**自托管加密货币流动性检测与算法交易机器人**

基于 Node.js 的自托管加密现货交易机器人，监控订单簿并发布库存感知报价，扫描跨交易所与三角套利机会。核心功能包括流动性检测（缺口、墙、扫荡）、Avellaneda–Stoikov 风格双向报价、订单簿失衡信号与风控限制。通过 ADAMANT 消息命令控制，可选 Telegram/CLI，附带本地健康 API，支持 Docker Compose 部署并依赖 MongoDB。仓库未附带经验证的历史回测数据，实盘套利为可选模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 订单簿流动性检测：缺口、大墙、扫荡事件的实时信号
- Avellaneda–Stoikov 风格智能双向报价与库存偏移
- 跨交易所 bid/ask 扫描与三角套利（默认仅扫描告警）
- ADAMANT 聊天命令控制，支持 Docker Compose 部署

## 适用场景

- 加密货币做市与库存感知报价
- 订单簿失衡与流动性扫荡策略研究
- 跨交易所价差与三角套利扫描
- 将流动性事件作为量化策略的特征或触发器

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: This project focuses on **liquidity-aware trading signals** instead of lagging indicators: it detects gaps, walls, 
> L200: - **AI/ML strategy dev** — Use liquidity events as features or triggers.

## 星数曲线

```mermaid
xychart-beta
    title "bigmacman1129/crypto-ai-trading-bot 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 200 --> 206
    line [201, 202, 203, 204, 205, 204, 204]
```

2026-11-18 201 → 2026-12-17 204（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e40c52d56351` · [字段定义](../../DATASET.md)*
