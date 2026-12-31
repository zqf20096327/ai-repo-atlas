# yyexee/nautilus-trader

⭐ 513 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/yyexee/nautilus-trader) · [官网](https://yyexee.github.io/nautilus-trader/) · 个人维护

**面向量化开发者的事件驱动回测与实盘交易引擎**

以 Rust 消息总线为核心、提供 Python 绑定的事件驱动交易引擎，将历史回测与实盘算法订单执行统一在同一量化框架内；同一策略代码可运行于确定性逐笔模拟与实时经纪会话，支持多资产订单簿建模、交易前组合风控，以及覆盖股票、衍生品、外汇与数字资产交易所的模块化适配器。从源码克隆运行，支持 TOML 配置发起回测，可自托管，MIT 许可，另有 Telegram 免费测试渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 消息总线核心 + Python 绑定
- 回测与实盘共用同一策略代码
- 多资产订单簿建模与交易前组合风控
- 股票/衍生品/外汇/数字资产模块化适配器

## 适用场景

- 对量化策略做确定性逐笔回测
- 将同一策略接入实时经纪会话执行
- 多资产（股票/外汇/加密）算法交易系统搭建

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L18: With a compiled Rust message-bus core underneath ergonomic Python bindings, nautilus-trader unifies historical back
> L25: python -m nautilus_trader backtest --config config.toml

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/nautilus-trader 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 512 --> 519
    line [518, 515, 513, 513]
```

2026-12-26 518 → 2026-12-31 513（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `87853b9ec810` · [字段定义](../../DATASET.md)*
