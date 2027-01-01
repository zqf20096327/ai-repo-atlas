# YavuzAkbay/TickerGlass

⭐ 87 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/YavuzAkbay/TickerGlass) · [官网](https://github.com/YavuzAkbay/TickerGlass/releases/latest) · 个人维护

**自托管的股票图表、筛选、回测与投资组合跟踪应用**

开源自托管的市场分析应用：提供 13 类图表类型、85+ 内置指标、70+ 绘图工具、多图同步布局、无代码策略回测、逐笔回放与纸面交易、市场筛选器、SEC 文件读取与带交易日志的投资组合跟踪。数据存本地 SQLite/PostgreSQL，行情可接 Yahoo Finance 等数据源或离线导入。AI 部分通过本地 Ollama 或自有 API key 的模型对图表和基本面做分析并标注支撑/阻力位。桌面版内置 Python 与 Node.js 运行时，也可 Docker Compose 自托管。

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

- 85+ 内置指标与 JavaScript 沙箱自定义指标
- 无代码策略回测与逐 K 线市场回放（含纸面交易）
- 本地 Ollama 模型做图表与基本面 AI 分析
- 数据本地存储，无遥测，多平台桌面包与 Docker 部署

## 适用场景

- 在自己机器上自托管一套股票图表与盯盘工具
- 对持仓做回测和投资组合表现分析
- 用本地模型对图表做技术面解读而不上传数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **Pro-grade stock charting, screening and portfolio tracking that runs on your own machine.**
> L56: |AI analyst for charts and fundamentals, local (Ollama) or your own API key|Cloud AI or none|✅|

## 星数曲线

```mermaid
xychart-beta
    title "YavuzAkbay/TickerGlass 星数(近 13 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 58 --> 89
    line [60, 61, 62, 63, 64, 65, 66, 67, 70, 71, 72, 74, 87]
```

2026-12-13 60 → 2027-01-01 87（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `10d578729a23` · [字段定义](../../DATASET.md)*
