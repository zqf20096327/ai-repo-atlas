# nteract/semiotic

⭐ 2,721 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/nteract/semiotic) · [官网](https://semiotic.nteract.io) · 组织维护

**面向 AI 辅助开发与流数据的 React 数据可视化组件库**

面向 React 的数据可视化库，提供 XY、分类、网络、地理、实时、物理等约 80 个图表组件，统一 accessor 驱动的 prop API，支持 Canvas 60fps 流式渲染、LinkedCharts 协同视图与 JSON 序列化互操作。针对 AI 辅助开发提供机器可读 schema、`semiotic/ai` 能力目录、MCP 服务器、CLI 校验（typo 建议、反模式检测）、数据预检与 AGENTS.md/llms.txt 等编码代理配套文件，并内置错误边界与无障碍基础设施。需 React 18.1+ 或 19，经 npm 安装。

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

- 约 80 个图表组件覆盖 XY/分类/网络/地理/实时/物理等家族，统一 accessor API
- 面向 AI 辅助开发：schema.json、能力目录、MCP 服务器、diagnoseConfig 反模式检测
- 实时图表 Canvas 60fps 渲染，ref 推送、衰减/脉冲/过期编码
- Vega-Lite spec 翻译为 Semiotic 图表，图表可序列化为 JSON/toURL

## 适用场景

- 在 React 应用中搭建监控仪表盘与实时指标图
- 绘制网络图、桑基图、地理流向等非常规图表
- 让编码代理生成并校验图表配置
- 构建多图联动（hover 高亮、brush 交叉过滤）的分析视图

## 场景标签

 · 领域:前端/数据可视化

## 证据(README 行号)

> L12: A React data visualization library designed for AI-assisted development and streaming data.
> L194: Semiotic is a data visualization library for React that combines broad chart
> L207: - **`semiotic/ai`** — a single import with the schema-backed chart capability catalog (XY, ordinal, network, realt

## 星数曲线

```mermaid
xychart-beta
    title "nteract/semiotic 星数(近 10 点)"
    x-axis ["2026-11-15", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2715 --> 2723
    line [2717, 2716, 2718, 2719, 2721, 2720, 2721, 2722, 2721, 2721]
```

2026-11-15 2,717 → 2026-12-14 2,721（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c2c71b1ce2a6` · [字段定义](../../DATASET.md)*
