# antvis/mcp-server-chart

⭐ 4,451 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/antvis/mcp-server-chart) · [官网](https://github.com/antvis/mcp-server-chart) · 组织维护 · 中文 README

**基于 AntV 的 MCP 服务器：让 AI 客户端生成 26+ 种图表**

TypeScript 实现的 MCP 服务器，提供 26+ 个图表生成工具（折线、柱状、桑基、思维导图、词云、地理地图等），供 Claude、VSCode、Cline、Cursor 等 MCP 客户端调用完成图表生成与数据分析。支持 SSE 与 Streamable 两种传输方式本地运行，也可通过 HTTP/SSE 部署到 aliyun、modelscope 等平台；默认使用官方免费图表生成服务，可通过环境变量指向 GPT-Vis-SSR 私有部署；支持禁用指定工具与生成记录服务，地理图工具仅支持中国地图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 26+ 种图表生成 MCP 工具，覆盖统计图、关系图与地图
- 支持 SSE 与 Streamable 传输，npm 全局安装或 docker-compose 部署
- 通过 VIS_REQUEST_SERVER 环境变量可切换私有部署的 GPT-Vis-SSR 服务
- 提供 chart-visualization 技能，自动选择图表类型

## 适用场景

- 在 Claude/Cursor 等 AI 客户端中对话式生成数据可视化图表
- 为 AI IDE 配置技能后自动选择合适图表类型并出图
- 私有环境下用 GPT-Vis-SSR 自建图表渲染服务

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol server for generating charts using AntV. We can use this mcp server for _chart generation_ 
> L13: This is a TypeScript-based MCP server that provides chart generation capabilities. It allows you to create various 
> L57: To use with `Desktop APP`, such as Claude, VSCode, Cline, Cherry Studio, Cursor, and so on, add the MCP server conf

## 星数曲线

```mermaid
xychart-beta
    title "antvis/mcp-server-chart 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4421 --> 4453
    line [4423, 4424, 4423, 4425, 4428, 4430, 4433, 4434, 4438, 4442, 4444, 4445, 4446, 4447, 4449, 4451, 4450, 4451, 4451]
```

2026-11-29 4,423 → 2026-12-28 4,451（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `59ff549a67e4` · [字段定义](../../DATASET.md)*
