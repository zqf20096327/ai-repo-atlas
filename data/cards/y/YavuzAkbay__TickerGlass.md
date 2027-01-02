# YavuzAkbay/TickerGlass

⭐ 106 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/YavuzAkbay/TickerGlass) · [官网](https://github.com/YavuzAkbay/TickerGlass/releases/latest) · 个人维护

**自托管股票图表、筛选、回测与投资组合追踪工具**

在本地运行的开源金融图表与交易研究平台，功能包括 85+ 内置指标、70+ 绘图工具、多图布局、市场筛选器、无代码策略回测、逐日盘中回放与模拟交易、投资组合追踪与经纪商 CSV 导入。数据本地存储于 SQLite/PostgreSQL，无遥测。提供 macOS/Windows/Linux 桌面应用与 Docker Compose 自托管（含 Unraid/NAS/Kubernetes 模板）。AI 分析部分支持通过 Ollama 本地模型或自带 API key 的云端模型解读图表与基本面。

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

- 85+ 指标、70+ 绘图工具、最多 16 图同步的多图布局
- 无代码策略回测（含止损、手续费、滑点、权益曲线）
- 本地 AI 图表与基本面分析（Ollama）或自有 API key 云端模型
- Docker Compose 一条命令自托管，预构建 amd64/arm64 镜像

## 适用场景

- 在自己的 NAS/服务器上自托管股票图表与筛选工具
- 无代码方式回测交易策略并生成绩效报告
- 追踪投资组合、导入经纪商 CSV 并记录交易日志
- 用本地 Ollama 模型对图表做支撑/阻力分析

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **Pro-grade stock charting, screening and portfolio tracking that runs on your own machine.**
> L56: |AI analyst for charts and fundamentals, local (Ollama) or your own API key|Cloud AI or none|✅|
> L93: - Ask AI about the chart: technical and fundamental analysis by a local model (Ollama) or a cloud model; finds leve

## 星数曲线

```mermaid
xychart-beta
    title "YavuzAkbay/TickerGlass 星数(近 14 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 58 --> 89
    line [60, 61, 62, 63, 64, 65, 66, 67, 70, 71, 72, 74, 87, 87]
```

2026-12-13 60 → 2027-01-02 87（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `db99c64bc955` · [字段定义](../../DATASET.md)*
