# koala73/worldmonitor

⭐ 91,408 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/koala73/worldmonitor) · [官网](https://www.worldmonitor.app) · 个人维护

**面向情报/监测场景的实时全球态势感知仪表盘，AI 聚合新闻与地缘数据**

开源（AGPL-3.0）的实时全球情报仪表盘，聚合新闻、地缘政治、金融、军事航班、网络、气候、能源等数据流，并以 AI 将新闻合成摘要简报。提供多种形态：Web 应用（world 及 tech/finance/commodity/happy/energy 变体）、Tauri 桌面应用（Windows/macOS/Linux）、终端仪表盘与 CLI（npm/brew）、Python/Ruby/Go SDK 以及 MCP 服务器与 REST API。支持用 Ollama 本地运行 AI 而无需 API key；本地开发需 Node.js 24，自托管可通过 Docker 一键脚本完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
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

- 新闻流经 AI 合成生成简报，支持 Ollama 本地 AI 且无需 API key
- 3D 地球（globe.gl）与 WebGL 平面地图（deck.gl）双地图引擎
- 提供 MCP 服务器、REST API、CLI 与 Python/Ruby/Go SDK 供 agent 与脚本调用
- 单一代码库派生 world/tech/finance/commodity/happy/energy 六个站点变体

## 适用场景

- 聚合追踪全球新闻、冲突与地缘政治信号做态势感知
- 在终端或桌面查看实时地图、市场与军事航班数据
- 让 AI agent 通过 MCP 工具或 API 获取监测数据

## 场景标签

 · 领域:情报监测/数据聚合仪表盘

## 证据(README 行号)

> L5: **Real-time global intelligence dashboard** — AI-powered news aggregation, geopolitical monitoring, and infrastructu
> L64: - **Local AI** — run everything with Ollama, no API keys required
> L137: - **MCP server** — `https://worldmonitor.app/mcp` (Streamable HTTP). Public `tools/list`; `tools/call` authenticat

## 星数曲线

```mermaid
xychart-beta
    title "koala73/worldmonitor 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 89211 --> 91607
    line [89798, 89850, 89939, 89410, 90361, 90458, 90492, 90539, 90592, 90639, 90697, 90772, 90842, 90898, 90941, 90990, 91015, 91070, 91113, 91180, 91223, 91262, 91280, 91319, 91366, 91408]
```

2026-10-31 89,798 → 2026-12-03 91,408（+1,610）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `d1a27d9b5493` · [字段定义](../../DATASET.md)*
