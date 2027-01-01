# tryopendata/openchart

⭐ 69 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/tryopendata/openchart) · [官网](https://openchart.steamfield.io) · 组织维护

**JSON 规格驱动的出版级图表引擎，支持 LLM 生成图表**

基于 JSON 规格的无头图表引擎：用户描述图表要传达的内容，引擎负责比例尺、标签布局、无障碍与响应式排版，输出出版级信息图。同一规格可在 React、Vue、Svelte、vanilla JS 中渲染，无需改动代码；支持 SVG/PNG/CSV 等导出、服务端静态渲染与深合并主题配置。因规格为纯 JSON，README 将其定位为 AI agent 的渲染目标：模型写规格，validateSpec 返回字段级错误供其修复，并配套 Claude Code skill 提供规格语法知识。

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

- JSON 规格驱动：人工与 LLM 均可编写，validateSpec 返回字段级错误
- 无头引擎，同一规格在 React/Vue/Svelte/vanilla JS 渲染
- 14+ 图表类型、表格、力导向网络、地图与 Sankey 流程图
- 服务端 renderStaticSVG 静态渲染，无需浏览器或 DOM shim

## 适用场景

- 在数据报告或出版物中生成排版一致的图表
- 让 AI agent 生成 JSON 规格并自动修复校验错误
- 服务端批量渲染静态 SVG 图表
- 构建带主题化图表与仪表盘的产品界面

## 场景标签

 · 领域:数据可视化/前端工具

## 证据(README 行号)

> L7: Publication-quality data graphics from a JSON spec. You describe what the chart should communicate, and the engine h
> L11: Because a chart is a JSON document, OpenChart works well as a render target for AI agents: the model writes the spe
> L147: OpenChart is the visualization layer for OpenData, an open source platform for discovering, exploring, and visuali

## 星数曲线

```mermaid
xychart-beta
    title "tryopendata/openchart 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 67 --> 70
    line [68, 69, 69]
```

2026-12-21 68 → 2027-01-01 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9cc3a5a4784d` · [字段定义](../../DATASET.md)*
