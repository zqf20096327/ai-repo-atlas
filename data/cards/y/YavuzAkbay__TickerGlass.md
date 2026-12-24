# YavuzAkbay/TickerGlass

⭐ 66 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/YavuzAkbay/TickerGlass) · [官网](https://github.com/YavuzAkbay/TickerGlass/releases/latest) · 个人维护

**自托管的股票图表、筛选、回测与投资组合跟踪应用**

在用户自己的机器上运行的股票图表与交易研究工具，功能覆盖多种图表类型、85+ 内置指标、70+ 绘图工具、多图布局、市场筛选器、无代码策略回测、逐笔回放与模拟交易、投资组合跟踪与经纪商 CSV 导入、SEC 文件与期权分析。数据本地存储于 SQLite/PostgreSQL，可接入 Yahoo Finance（无需 API key）或多家数据源。桌面版捆绑 Python/Node.js 运行时，免终端一键启动；服务器部署通过 Docker Compose。AI 部分提供图表与基本面分析问答，可用本地 Ollama 模型或自有 API key 的云模型。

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

- 85+ 内置指标与 70+ 绘图工具，支持 JavaScript 自定义指标沙箱
- 无代码策略回测，输出净值曲线、回撤与 Sharpe/Sortino 比率
- Ask AI 图表与基本面分析，支持本地 Ollama 模型或自有 API key
- 原生桌面应用（macOS/Windows/Linux）、Docker 自托管与 PWA 三种运行方式

## 适用场景

- 在本地管理自选股、图表与技术分析
- 用规则构建器对交易策略做回测
- 导入经纪商 CSV 跟踪持仓与交易日志
- 隐私优先环境下自托管行情与预警服务

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **Pro-grade stock charting, screening and portfolio tracking that runs on your own machine.**
> L56: |AI analyst for charts and fundamentals, local (Ollama) or your own API key|Cloud AI or none|✅|
> L29: - 🔒 **Your data stays with you.** Everything you create lives in a SQLite (or PostgreSQL) database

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c03d41542214` · [字段定义](../../DATASET.md)*
