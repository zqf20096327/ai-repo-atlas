# nteract/semiotic

⭐ 2,721 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/nteract/semiotic) · [官网](https://semiotic.nteract.io) · 组织维护

**面向 AI 辅助开发的 React 数据可视化库**

面向 React 18.1+/19 的数据可视化库，提供 XY、分类、网络、地理、实时、物理等图表组件家族，访问器驱动 API。针对 AI 辅助开发场景提供 schema 化的组件目录（semiotic/ai）、机器可读 prop schema、MCP 服务器、CLI 校验工具（semiotic-ai --doctor）、diagnoseConfig/auditData 诊断函数，以及 AGENTS.md/llms.txt 等 agent 上下文文件；每个图表内置错误边界与开发模式校验。Vega-Lite spec 可转换为 Semiotic 图表，图表可序列化为 JSON。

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

- schema 支撑的图表能力目录与机器可读 prop schema（ai/schema.json）
- MCP 服务器支持在任意 MCP 客户端中以工具方式渲染图表
- diagnoseConfig 与 auditData 提供反模式检测与数值预检
- 实时图表 canvas 渲染 60fps，ref 推送式流数据 API

## 适用场景

- 让编码助手生成并校验 React 图表配置
- 构建实时监控仪表盘与联动视图
- 将 Vega-Lite 配置迁移为 Semiotic 图表
- 需要网络图、地理图等非常规图表的 React 项目

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: A React data visualization library designed for AI-assisted development and streaming data.
> L207: - **`semiotic/ai`** — a single import with the schema-backed chart capability catalog (XY, ordinal, network, realt

## 星数曲线

```mermaid
xychart-beta
    title "nteract/semiotic 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 2715 --> 2723
    line [2717, 2716, 2718, 2719, 2721, 2720, 2721, 2722, 2721, 2721]
```

2026-11-18 2,717 → 2026-12-17 2,721（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1a517e615f49` · [字段定义](../../DATASET.md)*
