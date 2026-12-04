# nteract/semiotic

⭐ 2,721 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/nteract/semiotic) · [官网](https://semiotic.nteract.io) · 组织维护

**面向 AI 辅助开发的 React 数据可视化库**

Semiotic 是一个 React 数据可视化库，覆盖 XY、分类、网络、地理、实时、物理等九大类图表组件，支持流式数据 ref 推送渲染与 LinkedCharts 跨图联动。面向 AI 辅助开发场景提供 schema 化组件目录（semiotic/ai）、MCP 服务器、CLI 校验工具、anti-pattern 诊断函数，以及 AGENTS.md 与 llms.txt 等机器可读文档；另支持将 Vega-Lite 规格翻译为 Semiotic 图表。通过 npm 安装，依赖 React 18.1+ 或 19。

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

- 九大类图表组件：XY/分类/网络/地理/实时/物理等
- 提供 semiotic-mcp MCP 服务器供 MCP 客户端工具化渲染图表
- ai/schema.json 提供全组件机器可读 prop schema
- diagnoseConfig 与 auditData 提供反模式检测与数值预检

## 适用场景

- 在 React 应用中构建实时监控仪表盘与联动视图
- 让编码助手生成并校验图表配置
- 将现有 Vega-Lite 规格迁移为 Semiotic 图表
- 构建网络关系与地理可视化

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: A React data visualization library designed for AI-assisted development and streaming data.
> L203: Semiotic provides a workflow for generating, checking and repairing chart
> L207: - **`semiotic/ai`** — a single import with the schema-backed chart capability catalog (XY, ordinal, network, realt

## 星数曲线

```mermaid
xychart-beta
    title "nteract/semiotic 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2715 --> 2722
    line [2717, 2716, 2717, 2716, 2718, 2719, 2721, 2721]
```

2026-11-01 2,717 → 2026-12-04 2,721（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6f4fbbcdf807` · [字段定义](../../DATASET.md)*
