# nteract/semiotic

⭐ 2,721 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/nteract/semiotic) · [官网](https://semiotic.nteract.io) · 组织维护

**面向 AI 辅助开发的 React 数据可视化组件库**

Semiotic 是 React 数据可视化库，提供 XY、分类、网络、地理、实时、物理等约 90 个图表组件，支持流式数据 canvas 渲染、LinkedCharts 联动视图与 Vega-Lite 规格转换。库内置面向 AI 辅助开发的机制：schema 化的组件能力目录、MCP 服务器、CLI 配置校验工具、反模式诊断与数据预检函数，以及 AGENTS.md/llms.txt 等机器可读文档。依赖 React 18.1+ 或 19，经 npm 安装。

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

- 约 90 个图表组件，覆盖 XY、网络、地理、实时、物理等类别
- semiotic/ai 提供 schema 支撑的图表能力目录，针对 LLM 代码生成优化
- semiotic-mcp MCP 服务器支持在 MCP 客户端中做工具化图表渲染
- diagnoseConfig/auditData 提供配置反模式检测与数值预检

## 适用场景

- 在 React 应用中渲染折线、柱状、桑基图等标准图表
- 构建实时监控仪表盘，处理流式指标数据
- 让编码助手按 schema 生成并校验图表配置
- 将 Vega-Lite 规格转换为 Semiotic 图表组件

## 场景标签

 · 领域:前端开发/数据可视化

## 证据(README 行号)

> L12: A React data visualization library designed for AI-assisted development and streaming data.
> L207: - **`semiotic/ai`** — a single import with the schema-backed chart capability catalog (XY, ordinal, network, realt

## 星数曲线

```mermaid
xychart-beta
    title "nteract/semiotic 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 2715 --> 2723
    line [2717, 2716, 2718, 2719, 2721, 2720, 2721, 2722, 2721, 2721]
```

2026-11-19 2,717 → 2026-12-18 2,721（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `942dd4ee3fc0` · [字段定义](../../DATASET.md)*
