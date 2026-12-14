# BryanOoh/garage-ui

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/BryanOoh/garage-ui) · [官网](https://ui.bryangarage.dev) · 个人维护

**为 AI agent 产品提供单文件零依赖 React 图表与对话组件**

一个包含 20 个组件的 React UI 库：图表类（柱状、折线、桑基、漏斗、散点等，强调标注所问数值、上限与差距）与对话类（提示输入、消息流式渲染、反馈、附件、追问建议），以及 agent 相关组件（执行步骤、eval 记分卡、花费分解、agent 关系图）。每个组件是单个 .tsx 文件，零依赖、无图表库与 Tailwind 强制要求，通过 shadcn CLI 或直接复制文件安装，支持键盘与屏幕阅读器，样式由 --garage-* CSS 变量统一控制，labels prop 可重命名或翻译全部文案。面向构建 AI 产品的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个组件单 .tsx 文件、零依赖，可复制后任意修改
- 图表为 AI 回答场景设计：突出所问值、上限与差距并命名
- 支持 shadcn CLI 安装，并发布 llms.txt 与 agent skill 供编码代理使用
- 键盘可操作、屏幕阅读器朗读、明暗双主题与 tokens 设计标准

## 适用场景

- 给 AI 问答产品加图表展示 tool 返回的数值
- 搭建聊天与 agent 界面（输入、消息、反馈、附件）
- 展示 agent 运行的步骤、eval 结果与花费
- 需要可访问性（键盘/读屏）的数据可视化

## 场景标签

 · 领域:前端组件库/AI 应用开发

## 证据(README 行号)

> L23: **React charts built for your AI agents.** When a tool returns numbers, the answer shows a
> L30: Made for everyone building AI products. Designed by
> L33: Each component is one `.tsx` file, React only, with zero dependencies. Install

## 星数曲线

```mermaid
xychart-beta
    title "BryanOoh/garage-ui 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `041908890f05` · [字段定义](../../DATASET.md)*
