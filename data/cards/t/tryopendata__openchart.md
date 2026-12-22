# tryopendata/openchart

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/tryopendata/openchart) · [官网](https://openchart.steamfield.io) · 组织维护

**从 JSON spec 生成出版级图表的无头引擎，支持多框架渲染**

从 JSON spec 生成图表的 JavaScript 无头引擎：spec 描述图表意图，引擎负责比例尺、标签布局、无障碍和响应式排版，同一 spec 可在 React、Vue、Svelte 与原生 JS 中渲染。提供 14 类图表、表格、力导向网络、地图与桑基图，支持 SVG/PNG 等格式导出与服务端静态渲染。因 spec 是 JSON 文档，可作为 AI agent 的渲染目标：模型生成 spec，validateSpec 返回字段级错误供其修正，并提供 Claude Code 技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON spec 驱动的无头渲染引擎，React/Vue/Svelte/vanilla JS 共用同一 spec
- 14 类图表加表格、网络图、地图、桑基图，含动画与 scrollytelling
- 自动生成 alt 文本、ARIA 标签、键盘导航等无障碍能力
- validateSpec 返回字段级错误，支持 LLM 生成 spec 后自动修正循环

## 适用场景

- 在多个前端框架中以同一 spec 渲染出版级图表
- 让 AI agent 生成并迭代修改图表 spec
- 服务端渲染静态 SVG 图表，无需浏览器环境

## 场景标签

 · 领域:数据可视化

## 证据(README 行号)

> L11: Because a chart is a JSON document, OpenChart works well as a render target for AI agents: the model writes the spe
> L134: If you use Claude Code, the OpenChart skill gives Claude knowledge of the spec grammar, encoding rules, and design

## 星数曲线

```mermaid
xychart-beta
    title "tryopendata/openchart 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-21 68 → 2026-12-22 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2b36bec5f982` · [字段定义](../../DATASET.md)*
