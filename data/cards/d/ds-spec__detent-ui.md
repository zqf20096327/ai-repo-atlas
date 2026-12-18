# ds-spec/detent-ui

⭐ 149 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ds-spec/detent-ui) · [官网](https://detentui.com) · 组织维护

**面向 AI 产品的 React 组件库：提示框、模型选择器、diff 审查等**

以 shadcn CLI 分发的 React 源码组件库，定位 AI 产品界面：25 个组件与 5 个 blocks 免费（MIT），付费 Pro 版解锁其余组件、blocks 与完整应用模板。组件覆盖提示输入、模型与算力选择（显示耗时与成本）、agent 运行瀑布图、语音转写播放器、diff 逐块审查、evals 对比等界面；安装后源码落入用户仓库，读取 shadcn 主题 token。要求 React 19 与 Tailwind CSS v4，在 Next.js App Router 或 Vite 项目中使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 shadcn CLI 安装，TypeScript 源码进入用户仓库并读取 shadcn 主题 token
- 25 组件 + 5 blocks 免费 MIT；Pro 一次性 $149 解锁全部 49 组件、21 blocks 与 2 模板
- 提供 MCP server、llms.txt 与每页 markdown 副本，供编码 agent 检索选用组件
- 图表组件附一句话说明（baseline/outlook/funnel/histogram 等），动画遵循 prefers-reduced-motion

## 适用场景

- 为 agent 应用搭建 prompt 输入、运行监控与工具审批界面
- 构建模型选择器，展示不同推理档位的耗时与成本
- 做 agent 代码变更的 hunk 级 diff 审查与 evals 对比页
- 为 AI agent 产品快速起一个完整应用或落地页模板

## 场景标签

 · 领域:前端/UI 组件库

## 证据(README 行号)

> L40: Detent UI is a React component library for AI products and SaaS apps. It covers the parts of an AI product that are
> L46: Everything installs with the shadcn CLI. The TypeScript source lands in your project, takes your theme, and is your

## 星数曲线

```mermaid
xychart-beta
    title "ds-spec/detent-ui 星数(近 9 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 124 --> 150
    line [126, 130, 139, 142, 145, 146, 147, 148, 148]
```

2026-12-05 126 → 2026-12-18 148（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c6bfd4e30a47` · [字段定义](../../DATASET.md)*
