# PkLavc/Autotrader

⭐ 52 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/PkLavc/Autotrader) · [官网](https://pklavc.com/Autotrader) · 个人维护

**基于 Kronos 模型的每日自动预测与模拟炒股系统**

以 Kronos 金融基础模型为预测核心的自动化研究/模拟交易平台：每日下载美股数据、生成信号、按风控约束构建组合，并通过 GitHub Actions 在收盘后自动运行模拟账本。机制上强调账本与券商账户分离、防前视偏差（同一会话至多处理一次、当日 K 线延迟至 16:15 后采用）、种子化预测采样与多重仓位/现金上限。默认仅模拟交易，实盘需显式配置多项安全门；监控范围为 49 只美股/ETF，CPU 运行时下每次至多 28 个标的进入预测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Kronos 基础模型生成市场预测，GitHub Actions 每日自动执行
- 防前视与可复现机制：会话去重、当日 K 线延迟、按标的与日期播种采样
- 多账户私有 fleet（Cloudflare D1 注册、隔离队列、账户间隔离）
- Alpaca 券商 paper 模式接入与多重安全门控

## 适用场景

- 用模拟盘自动跟踪一套基于模型预测的交易策略
- 研究金融预测信号在每日会话流程中的工程化落地
- 对比 SPY 等基线回放历史预测做 walk-forward 验证

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: Autonomous daily-market research and guarded broker-execution platform powered by the
> L100: predicted by Kronos. Asset history is not reset and no broker live gate changes.
> L223: Kronos produces raw forecasts, not guaranteed alpha. The present fixed universe can carry

## 星数曲线

```mermaid
xychart-beta
    title "PkLavc/Autotrader 星数(近 20 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 39 --> 58
    line [40, 42, 43, 45, 47, 48, 49, 48, 51, 49, 51, 53, 54, 56, 57, 49, 50, 51, 52, 52]
```

2026-11-21 40 → 2026-12-20 52（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8514f6756ec0` · [字段定义](../../DATASET.md)*
