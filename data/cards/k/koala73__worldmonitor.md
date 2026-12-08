# koala73/worldmonitor

⭐ 91,557 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/koala73/worldmonitor) · [官网](https://www.worldmonitor.app) · 个人维护

**实时全球情报仪表盘：地缘政治、冲突、市场与国家风险监控**

开源的实时全球情报考察工具，聚合地缘政治、冲突、航运咽喉、市场与国家风险数据，以 Web 应用、桌面应用（Tauri）、终端仪表盘、CLI、REST API 和 MCP server 多种形式提供。新闻由 AI 合成为简报，支持用 Ollama 本地运行、无需 API key。核心功能包括双地图引擎（3D 地球与 WebGL 平面地图）、国家不稳定指数 CII、跨流信号关联，以及面向 agent 的 SDK（Python/Ruby/Go 等）。自托管需 Node.js 24，支持 Docker 一键安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- MCP server（Streamable HTTP）与 Agent Skills 发布，面向 agent 与脚本访问
- 本地 AI：通过 Ollama 运行，无需 API key
- 双地图引擎：globe.gl 3D 地球与 deck.gl WebGL 平面图共享图层目录
- CII v14：31 个 Tier-1 国家的实时不稳定指数与 24 小时变动

## 适用场景

- 跟踪全球冲突、军事航班与网络安全事件的实时态势
- 查询国家风险与不稳定指数辅助决策
- 通过 MCP/REST API 把地缘情报接入 agent 工作流
- 自托管私有化部署情报仪表盘

## 场景标签

 · 领域:情报/监控与数据聚合

## 证据(README 行号)

> L5: **Real-time global intelligence dashboard** — AI-powered news aggregation, geopolitical monitoring, and infrastructu
> L50: |**MCP server**|`https://worldmonitor.app/mcp`|MCP Overview|
> L137: - **MCP server** — `https://worldmonitor.app/mcp` (Streamable HTTP). Public `tools/list`; `tools/call` authenticat

## 星数曲线

```mermaid
xychart-beta
    title "koala73/worldmonitor 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 90242 --> 91676
    line [90361, 90458, 90492, 90539, 90592, 90639, 90697, 90772, 90842, 90898, 90941, 90990, 91015, 91070, 91113, 91180, 91223, 91262, 91280, 91319, 91366, 91408, 91449, 91483, 91519, 91557, 91557]
```

2026-11-08 90,361 → 2026-12-08 91,557（+1,196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cdee8fbc83df` · [字段定义](../../DATASET.md)*
