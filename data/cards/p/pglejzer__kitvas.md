# pglejzer/kitvas

⭐ 6 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/pglejzer/kitvas) · 个人维护

**Claude Code 插件：用自家设计系统生成 UI 原型并可视化编辑**

以 Claude Code 插件形式分发，面向开发者与设计系统维护者：先从项目的设计系统（组件包、文件夹、Figma 文件、网站或截图）学习生成 kit，再按描述生成仅使用 kit 内组件与 token 的 React 原型草稿。每份草稿在真实浏览器中做无障碍、布局与运行时检查并自动修复；本地 studio 提供可视化编辑器，改动直接写入草稿的 TSX/SCSS 或 Tailwind 类，按版本管理，最后可通过 handoff 写入用户项目的技术栈或导出到 Figma。生成过程消耗 Claude 用量，编辑器与检查本身不调用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从组件包/Figma/网站/截图学习生成 kit，Angular 组件包可自动编译为 React kit
- 真实浏览器自动检查草稿的无障碍、布局与运行时错误，并逐个操作控件
- 本地 studio 可视化编辑，改动写入草稿源码并按版本管理
- handoff 支持写入任意技术栈项目或导出 Figma 可编辑图层

## 适用场景

- 为已有设计系统的产品快速生成新页面原型
- 在本地 studio 里可视化调整 AI 生成的草稿
- 把成熟的 React 原型草稿交接进 Next.js/Vue/Angular 等项目
- 为 Angular 组件包生成原型而无需手写 kit

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: A prototype made by an AI usually looks like nobody's product. It uses generic buttons and invented colours, and yo
> L19: - **Build.** Prototypes are made from your own components, tokens and icons.
> L67: - `/kitvas:compose` turns a description of a screen into a brief and a layout, and writes each section with the kit

## 星数曲线

```mermaid
xychart-beta
    title "pglejzer/kitvas 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-10 5 → 2026-12-20 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `5c5836672ce6` · [字段定义](../../DATASET.md)*
