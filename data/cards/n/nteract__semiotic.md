# nteract/semiotic

⭐ 2,722 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nteract/semiotic) · [官网](https://semiotic.nteract.io) · 组织维护

**面向 AI 辅助开发的 React 数据可视化库**

Semiotic 是一个 React 数据可视化库，覆盖 XY 图、分类图、网络图、地理图、实时流数据图等约 80 个图表组件，采用 accessor 驱动的统一 prop API。针对 AI 辅助开发场景提供机器可读的组件 schema、能力清单、诊断函数（diagnoseConfig/auditData）、命令行校验工具以及 MCP server，供编码助手生成、检查和修复图表配置。需 React 18.1+ 或 19，通过 npm 安装；地理图需可选的 world-atlas peer 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 80 个图表组件分 XY/分类/网络/地理/实时/物理等家族，统一 accessor API
- 面向 AI 辅助开发的 schema、能力目录与诊断工具（diagnoseConfig、auditData、CLI doctor）
- 提供 MCP server 供 MCP 客户端进行工具化图表渲染
- 实时图表 canvas 60fps 渲染，ref 推送 API，支持衰减与过期标记

## 适用场景

- 在 React 应用中渲染折线、柱状、网络、地理等图表
- 监控仪表盘中消费流式实时数据
- 让编码助手依据 schema 与诊断工具生成并校验图表代码

## 场景标签

 · 领域:前端/数据可视化

## 证据(README 行号)

> L12: A React data visualization library designed for AI-assisted development and streaming data.
> L205: Semiotic provides a workflow for generating, checking and repairing chart
> L211: - **`npx -y -p semiotic semiotic-mcp`** — an MCP server for tool-based chart rendering in any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "nteract/semiotic 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2715 --> 2723
    line [2716, 2718, 2719, 2721, 2720, 2721, 2722, 2721, 2722, 2722]
```

2026-11-25 2,716 → 2026-12-24 2,722（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c37e0d91d9de` · [字段定义](../../DATASET.md)*
