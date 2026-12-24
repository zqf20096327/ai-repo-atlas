# tryopendata/openchart

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/tryopendata/openchart) · [官网](https://openchart.steamfield.io) · 组织维护

**给开发者和 AI agent 用 JSON 规范生成出版级图表**

一个由 JSON 规范驱动的图表引擎：用户或 LLM 编写描述图表内容的 JSON，引擎负责比例尺、标签布局、无障碍与响应式排版，输出 SVG/Canvas 图形。核心为无头编译器（core/engine 包无 DOM 依赖），同一规范可在 React、Vue、Svelte 与原生 JS 中渲染。支持 14 类图表、表格、力导向网络图、地图、Sankey 图、主题定制、导出多种格式，并提供 validateSpec 的字段级错误返回以便 LLM 修正。v10 当前为 release candidate，默认安装仍选稳定 v9。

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

- JSON 规范跨 React/Vue/Svelte/原生 JS 无头渲染
- validateSpec 返回字段级错误，支持 LLM 生成后自动修正
- 支持图表、表格、网络图、地图、Sankey 等 14+ 可视化类型
- 服务端 renderStaticSVG 无需浏览器或 DOM shim

## 适用场景

- 让 AI agent 直接输出 JSON 规范来生成图表
- 在数据报告或发布系统中嵌入出版级图表
- 服务端批量渲染静态 SVG 图形
- 构建包含表格、地图与流程图的仪表盘

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Publication-quality data graphics from a JSON spec. You describe what the chart should communicate, and the engine h
> L11: Because a chart is a JSON document, OpenChart works well as a render target for AI agents: the model writes the spe

## 星数曲线

```mermaid
xychart-beta
    title "tryopendata/openchart 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-21 68 → 2026-12-24 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e7bc028f70e0` · [字段定义](../../DATASET.md)*
