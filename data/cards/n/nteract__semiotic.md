# nteract/semiotic

⭐ 2,719 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/nteract/semiotic) · [官网](https://semiotic.nteract.io) · 组织维护

**面向 AI 辅助开发的 React 数据可视化组件库**

React 数据可视化库，覆盖 XY、分类、网络、地理、实时、物理等图表族，统一以 accessor 驱动的 prop API 使用。为 AI 辅助开发提供配套机制：机器可读的组件 prop schema、面向 LLM 的能力目录入口（semiotic/ai）、MCP 服务器、CLI 校验工具（typo 提示与反模式检测）、diagnoseConfig/auditData 诊断函数，以及 AGENTS.md/llms.txt 等面向编码代理的文档。要求 React 18.1+ 或 19；地理示例需可选的 world-atlas peer 依赖。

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

- 按图表族组织的 React 组件（XY/分类/网络/地理/实时/物理等）
- semiotic/ai 提供 schema 支撑的图表能力目录，面向 LLM 代码生成
- semiotic-mcp MCP 服务器支持在任意 MCP 客户端中做工具化图表渲染
- diagnoseConfig 与 auditData 提供反模式与数值预检诊断

## 适用场景

- 在 React 应用中绘制折线、柱状、网络图与地理可视化
- 构建基于流式数据的实时监控仪表盘
- 借助 MCP 服务器让编码代理生成并校验图表配置
- 将 Vega-Lite 规格转换为 Semiotic 图表

## 场景标签

 · 领域:前端开发/数据可视化

## 证据(README 行号)

> L12: A React data visualization library designed for AI-assisted development and streaming data.
> L194: Semiotic is a data visualization library for React that combines broad chart
> L207: - **`semiotic/ai`** — a single import with the schema-backed chart capability catalog (XY, ordinal, network, realt

## 星数曲线

```mermaid
xychart-beta
    title "nteract/semiotic 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-01"]
    y-axis "stars" 2715 --> 2720
    line [2716, 2717, 2716, 2717, 2716, 2718, 2719, 2719]
```

2026-10-29 2,716 → 2026-12-01 2,719（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `63084ebfd19d` · [字段定义](../../DATASET.md)*
