# koala73/worldmonitor

⭐ 96,743 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/koala73/worldmonitor) · [官网](https://www.worldmonitor.app) · 个人维护

**面向情报分析者的实时全球地缘/冲突/市场监控仪表盘**

开源实时全球情报仪表盘：聚合带署名的新闻与 OSINT 信息流，提供冲突、海运、航空、市场、网络、气候等地图图层，并给出 31 个国家的国家不稳定指数（CII）。可通过 Web 应用、Tauri 桌面端、终端仪表盘、CLI、REST API、多语言 SDK 与 MCP server 使用。核心仪表盘免费且可自托管（AGPL-3.0）；Pro 订阅提供 AI 分析师、定时摘要与更高 MCP 限额；本地 AI 可走 Ollama，无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 45,160 位贡献者
- 涨星:近 1 天 **+79**(自 20261016 起算)
- 安装:pypi 包 `worldmonitor-sdk` 月下载 669
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:MCP / OLLAMA

## 能力要点

- Web/桌面/终端/CLI/REST API/SDK/MCP 七种使用入口
- 3D 地球（globe.gl）与 WebGL 平面地图（deck.gl）双地图引擎
- 本地 AI 支持 Ollama，无需 API key
- MCP server 与 Agent Skills 发布，面向 agent 与脚本访问

## 适用场景

- 自托管一张实时全球事件监控大地图
- 用终端仪表盘在 shell 里看新闻、市场与冲突图层
- 通过 MCP 把全球情报数据接入自己的 agent
- 跟踪重点国家的不稳定指数与 24 小时变化

## 场景标签

 · 领域:情报/数据监控仪表盘

## 证据(README 行号)

> L5: **Real-time global intelligence dashboard** — AI-powered news aggregation, geopolitical monitoring, and infrastructu
> L55: |Dashboard AI|Cached briefs & browser-side Transformers.js (no hosted AI chat)|WM Analyst chat, Scenario Engine, Ro
> L91: - **Local AI** — run everything with Ollama, no API keys required

## 星数曲线

```mermaid
xychart-beta
    title "koala73/worldmonitor 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 90929 --> 97173
    line [91449, 91483, 91519, 91557, 91610, 91869, 92456, 93089, 93634, 94316, 94878, 95067, 95375, 95566, 95702, 95852, 95947, 96029, 96091, 96146, 96189, 96232, 96276, 96454, 96560, 96653, 96653]
```

2026-12-04 91,449 → 2027-01-02 96,653（+5,204）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6f0b22a2b3a2` · [字段定义](../../DATASET.md)*
