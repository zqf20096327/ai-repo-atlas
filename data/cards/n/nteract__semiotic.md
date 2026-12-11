# nteract/semiotic

⭐ 2,722 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/nteract/semiotic) · [官网](https://semiotic.nteract.io) · 组织维护

**为 AI 辅助开发设计的 React 数据可视化组件库**

面向 React 的数据可视化库，提供 XY、分类、网络、地理、实时、物理等 9 类共 80 余个图表组件，统一 accessor 驱动的 prop API。库内置面向 AI 辅助开发的工作流：schema 化的组件目录、JSON 属性 schema、MCP 服务器、命令行校验工具与反模式诊断；同时提供 Vega-Lite 规格转换、串流数据的 ref 推送渲染、LinkedCharts 联动视图与无障碍支持。要求 React 18.1+ 或 19，通过 npm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 类图表族（XY/分类/网络/地理/实时/物理/数值/自定义布局/联动）统一 API
- semiotic/ai 提供 schema 支撑的图表能力目录与机器可读属性 schema
- MCP 服务器（semiotic-mcp）与 CLI doctor 校验、diagnoseConfig 反模式检测
- 实时图表基于 canvas 的 ref 推送 API，内置衰减/脉冲/过期编码

## 适用场景

- 在 React 应用中渲染实时监控仪表盘与流式指标图
- 用联动视图构建跨图表高亮/筛选的分析看板
- 让编码助手按 schema 生成、校验并修复图表配置
- 从 Vega-Lite 规格迁移到 Semiotic 图表

## 场景标签

 · 领域:前端/数据可视化

## 证据(README 行号)

> L12: A React data visualization library designed for AI-assisted development and streaming data.
> L194: Semiotic is a data visualization library for React that combines broad chart
> L203: Semiotic provides a workflow for generating, checking and repairing chart

## 星数曲线

```mermaid
xychart-beta
    title "nteract/semiotic 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2715 --> 2723
    line [2717, 2716, 2718, 2719, 2721, 2720, 2721, 2722, 2722]
```

2026-11-12 2,717 → 2026-12-11 2,722（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c7e6c105c3d7` · [字段定义](../../DATASET.md)*
