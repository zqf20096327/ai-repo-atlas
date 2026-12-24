# YavuzAkbay/TickerGlass

⭐ 66 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/YavuzAkbay/TickerGlass) · [官网](https://github.com/YavuzAkbay/TickerGlass/releases/latest) · 个人维护

**自托管股票图表、筛选、回测与持仓追踪工具**

运行在本地机器上的开源股票分析平台：提供蜡烛图等 10 余种图表类型、85+ 内置指标、70+ 绘图工具、多图表同步布局、市场筛选器、无代码策略回测、逐棒行情回放与纸面交易、持仓追踪与经纪商 CSV 导入。数据本地存储于 SQLite/PostgreSQL，行情来自 Yahoo Finance 或 Twelve Data、Alpaca 等可选源。内置 Ask AI 功能，可用本地模型（Ollama）或自有 API key 的云模型分析图表与基本面。分发形式包括 macOS/Windows/Linux 原生应用与 Docker Compose 自托管。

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
- 无代码策略回测器，输出净值曲线、Sharpe/Sortino 等指标
- Ask AI：本地（Ollama）或云模型读取图表并标注支撑/阻力
- 多架构 Docker 镜像，可运行于 NAS 与 Raspberry Pi

## 适用场景

- 在本地管理自选股清单、画线与技术指标分析
- 用规则构建器对策略做回测并查看绩效报告
- 导入券商 CSV 追踪持仓与交易日志
- 在 NAS 上自托管供多用户使用的行情与预警服务

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **Pro-grade stock charting, screening and portfolio tracking that runs on your own machine.**
> L53: |AI analyst for charts and fundamentals, local (Ollama) or your own API key|Cloud AI or none|✅|
> L83: - Ask AI about the chart: technical and fundamental analysis by a local model (Ollama) or a cloud model; finds leve

## 星数曲线

```mermaid
xychart-beta
    title "YavuzAkbay/TickerGlass 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 59 --> 67
    line [60, 61, 62, 63, 64, 65, 66, 66]
```

2026-12-13 60 → 2026-12-24 66（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `7558ad87bb35` · [字段定义](../../DATASET.md)*
