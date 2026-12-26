# tryopendata/openchart

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tryopendata/openchart) · [官网](https://openchart.steamfield.io) · 组织维护

**从 JSON spec 生成出版级图表的无头引擎**

以纯 JSON 对象描述图表的无头渲染引擎，引擎负责比例尺、标签排布、无障碍与响应式布局，同一 spec 可在 React、Vue、Svelte 或 vanilla JS 中渲染且无需改代码。图表类型覆盖柱/线/面/点/饼/蜂群/直方/华夫/日历等，另含表格、力导向网络、地图与桑基图。JSON spec 格式使人类与 LLM 均可编写，validateSpec 返回字段级错误供模型修正，并附带 server 端 renderStaticSVG 与 Apache 2.0 许可。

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

- JSON spec 描述图表，人类与 LLM 均可编写
- 无头引擎：同一 spec 跨 React/Vue/Svelte/vanilla JS 渲染
- 内置无障碍能力：自动 alt 文本、ARIA 标签、键盘导航
- 提供 Claude Code skill，使模型按 spec 语法生成图表

## 适用场景

- 在多前端框架项目中用同一 spec 统一渲染图表
- 让 AI agent 通过写 JSON spec 产出并迭代修正图表
- 服务端静态渲染 SVG/PNG 导出用于出版排版

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: The spec is a plain JSON object that both humans and LLMs can author. The headless engine means the same spec render
> L11: Because a chart is a JSON document, OpenChart works well as a render target for AI agents: the model writes the spe

## 星数曲线

```mermaid
xychart-beta
    title "tryopendata/openchart 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-21 68 → 2026-12-26 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `31c95e952f86` · [字段定义](../../DATASET.md)*
