# YavuzAkbay/TickerGlass

⭐ 63 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/YavuzAkbay/TickerGlass) · [官网](https://github.com/YavuzAkbay/TickerGlass/releases/latest) · 个人维护

**自托管股票图表、选股、回测与持仓追踪工具**

本地运行的开源股票分析工具：提供蜡烛图等 85+ 指标图表、选股器与行业热力图、无代码策略回测、逐 bar 市场回放与模拟交易、带券商 CSV 导入的持仓追踪与交易日志。数据可接 Yahoo Finance 或 Twelve Data、Alpaca 等数据源，全部数据存于本地 SQLite/PostgreSQL。桌面版内置 Python 与 Node.js 运行时，也可用 Docker Compose 自托管，服务器端持续评估告警并通过 Telegram、邮件、webhook 等推送。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 85+ 内置指标与 70+ 绘图工具，支持 JavaScript 自定义指标
- 无代码策略回测，输出净值曲线、Sharpe/Sortino 等报告
- Ask AI 面板：本地 Ollama 或自带 API key 做图表与基本面分析
- 多架构 Docker 镜像（amd64/arm64），支持 Unraid/TrueNAS/Kubernetes 模板

## 适用场景

- 在没有付费墙限制下做多图表布局与技术分析
- 用规则生成器筛选股票并设置服务器端告警
- 导入券商 CSV 追踪持仓与基准对比收益
- 在本地 NAS 上私有化部署行情与回测工具

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **Pro-grade stock charting, screening and portfolio tracking that runs on your own machine.**
> L53: |AI analyst for charts and fundamentals, local (Ollama) or your own API key|Cloud AI or none|✅|
> L83: - Ask AI about the chart: technical and fundamental analysis by a local model (Ollama) or a cloud model; finds leve

## 星数曲线

```mermaid
xychart-beta
    title "YavuzAkbay/TickerGlass 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 59 --> 64
    line [60, 61, 62, 63]
```

2026-12-13 60 → 2026-12-18 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f817dd2aabdc` · [字段定义](../../DATASET.md)*
