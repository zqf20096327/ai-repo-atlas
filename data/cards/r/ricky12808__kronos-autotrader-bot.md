# ricky12808/kronos-autotrader-bot

⭐ 111 · HTML · 推送 2026-12-25 · [GitHub](https://github.com/ricky12808/kronos-autotrader-bot) · 个人维护

**定时扫描市场并用 Kronos 预测、模拟交易的股票机器人**

基于 Kronos 模型的美股模拟交易工具：按 GitHub Actions 定时调度每日市场扫描，下载复权日线数据，对候选股票生成预测并对信号排序；在固定仓位与现金限制下将排序信号转为模拟持仓，于下一交易时段开盘价执行模拟买入，记录含滑点与佣金的独立审计账本。内置 NYSE 节假日排除与状态审计检查；券商实盘通道默认禁用，需显式配置凭证与安全门槛，实盘模式硬锁定。提供 Windows 10/11 x64 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日定时预测与信号排序（Kronos 模型）
- 风险限制下的模拟持仓（最大仓位与最低现金约束）
- 下一开盘价的模拟成交，含滑点与佣金记录
- 券商通道默认禁用，实盘模式硬锁定

## 适用场景

- 自动化运行每日美股信号扫描与模拟交易
- 以固定仓位规则回测式验证交易策略
- 在不开通实盘的情况下跟踪预测信号的模拟表现

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L16: Schedule a daily market scan and the Kronos Autotrader Bot forecasts eligible stocks, ranks signals under fixed pos
> L27: 1. **Daily forecast and ranking** — Downloads adjusted daily prices, forecasts eligible stocks with Kronos, and ran

## 星数曲线

```mermaid
xychart-beta
    title "ricky12808/kronos-autotrader-bot 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-24", "2026-12-26"]
    y-axis "stars" 109 --> 112
    line [110, 111, 111]
```

2026-12-14 110 → 2026-12-26 111（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `885948890037` · [字段定义](../../DATASET.md)*
