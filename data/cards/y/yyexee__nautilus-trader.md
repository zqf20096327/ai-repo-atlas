# yyexee/nautilus-trader

⭐ 515 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/yyexee/nautilus-trader) · [官网](https://yyexee.github.io/nautilus-trader/) · 个人维护

**给交易开发者的事件驱动回测/实盘交易引擎**

Rust 内核加 Python 策略 API 的事件驱动交易引擎，回测与实盘共用同一架构，提供订单管理、风险检查与交易所适配器，支持确定性回放以保持研究到实盘的一致性。README 给出 git clone 源码获取方式与 backtest CLI 命令，可自托管运行，另有免费 beta 渠道通过 Telegram 提供。主题标签含 ai，但 README 内容未描述 AI 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 内核 + Python 策略 API
- 回测与实盘共用事件驱动架构
- 订单管理、风险检查与交易所适配器
- 确定性回放与研究到实盘一致性

## 适用场景

- 用 Python 编写策略做事件驱动回测
- 从研究环境迁移到实盘交易执行
- 本地自托管运行交易引擎

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **Production-grade Rust-native event-driven trading engine**
> L20: - Rust core with a Python strategy API
> L30: python -m nautilus_trader backtest --config config.toml

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/nautilus-trader 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 514 --> 519
    line [518, 515]
```

2026-12-26 518 → 2026-12-27 515（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `bb9455c813a7` · [字段定义](../../DATASET.md)*
