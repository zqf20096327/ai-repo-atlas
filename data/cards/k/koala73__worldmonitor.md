# koala73/worldmonitor

⭐ 96,189 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/koala73/worldmonitor) · [官网](https://www.worldmonitor.app) · 个人维护

**实时全球情报仪表盘：地图聚合地缘/冲突/市场情报，可选本地 AI 分析**

以 TypeScript 构建的开源（AGPL-3.0）实时全球情报平台，提供 Web 仪表盘、桌面应用（Tauri）、终端界面、REST API、MCP 服务器与多语言 SDK。聚合新闻与 OSINT 源，展示冲突、海运、航空、金融、网络、气候等图层，并计算 31 个国家的国家不稳定指数（CII）。AI 为其中一层功能：AI 合成新闻简报、Analyst 聊天、定时摘要，可通过 Ollama 本地运行或接入 OpenAI 兼容端点；核心地图与数据面板在无 API key、无 AI 时亦可运行。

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

- 双地图引擎：globe.gl 3D 地球与 deck.gl WebGL 平面图共享图层目录
- 本地 AI：通过 Ollama 运行，无需 API key
- MCP 服务器与 Agent Skills 扩展，面向 agent 与脚本编程访问
- 提供 Python/Ruby/Go/npm 等 SDK 与多平台桌面安装包

## 适用场景

- 持续跟踪全球冲突、海运咽喉与军事航班的态势感知
- 通过 MCP 在 agent 工作流中调用国家风险与情报数据
- 自托管一套私人 OSINT 情报监控面板
- 用本地 Ollama 生成每日地缘/市场 AI 简报

## 场景标签

 · 领域:情报/数据可视化平台

## 证据(README 行号)

> L5: **Real-time global intelligence dashboard** — AI-powered news aggregation, geopolitical monitoring, and infrastructu
> L55: |Dashboard AI|Cached briefs & browser-side Transformers.js (no hosted AI chat)|WM Analyst chat, Scenario Engine, Ro
> L91: - **Local AI** — run everything with Ollama, no API keys required

## 星数曲线

```mermaid
xychart-beta
    title "koala73/worldmonitor 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 90727 --> 96685
    line [91223, 91262, 91280, 91319, 91366, 91408, 91449, 91483, 91519, 91557, 91610, 91869, 92456, 93089, 93634, 94316, 94878, 95067, 95375, 95566, 95702, 95852, 95947, 96029, 96091, 96146, 96189]
```

2026-11-27 91,223 → 2026-12-26 96,189（+4,966）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7dc98cf5f2dd` · [字段定义](../../DATASET.md)*
