# Timelk/open-tradingview

⭐ 11 · TypeScript · MIT · 推送 2026-10-01 · [GitHub](https://github.com/Timelk/open-tradingview) · 个人维护 · 中文 README

**给加密交易者的本地图表分析工作台，可通过 MCP 让 AI Agent 读图标注**

本地运行的加密货币图表与分析工作区，基于 Svelte 5 + TypeScript，使用自研 WebGL2 渲染器（Canvas 回退）。功能覆盖三类形态识别（经典结构、谐波比例、量价共振）、7 种内置指标（MA/EMA/布林带/MACD/KDJ/RSI 等）、14 个结构/成交量模块（BOS/CHoCH、FVG、Order Blocks、VSA、Wyckoff）与订单流工具。本地 Node 服务提供公共行情传输、SQLite 存档与 MCP 桥，支持 AI 客户端通过 21 个 MCP 工具读取图表数据并进行可撤销的标注写入。无内置托管模型账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自研 WebGL2/Canvas 渲染器，支持缩放、平移与多窗格指标布局
- 三类形态族（经典/谐波/量价共振）与 14 个结构成交量模块
- 本地 MCP 桥提供 21 个工具，供 AI 客户端读取图表与标注
- Binance 公共行情无需 API key 即可使用

## 适用场景

- 本地浏览和分析加密货币行情图表与市场结构
- 让 AI Agent 通过 MCP 读取图表数据并自动绘制支撑阻力标注
- 搜索行情、管理自选列表并回放历史分析

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: A local crypto charting and analysis workspace with a custom WebGL renderer, three pattern families, technical indi
> L104: The local MCP bridge gives an agent structured access to candles, indicator outputs, patterns, market structure, d
> L113: - Use your own AI client; no hosted model account is built into the app.

## 星数曲线

```mermaid
xychart-beta
    title "Timelk/open-tradingview 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-16 11 → 2026-12-19 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `1899dcb6fd3f` · [字段定义](../../DATASET.md)*
