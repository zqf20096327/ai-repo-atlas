# wzc520pyfm/open-intelligent-ui

⭐ 999 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wzc520pyfm/open-intelligent-ui) · [官网](https://open-intelligent-ui.pages.dev) · 个人维护 · 中文 README

**无组件目录的生成式 UI 库：模型按 UI SDK 与 DESIGN.md 写界面**

面向前端开发者与 agent 产品构建者的生成式 UI 工具包：模型生成 IUI 标记，渲染器把流式输出转为可交互界面；UI SDK 提供 55 个组件（367 个部件）的行为，模型负责布局、SVG 与 CSS 的形态设计。`parseDesign`/`designToCss` 将 DESIGN.md 设计令牌转为 CSS 变量并注入系统提示，切换 DESIGN.md 即切换主题。提供 `checkMarkup`+`repairMessage` 的输出校验与自动修复回路，支持 React/Vue/Svelte/Solid/Web Components 五种渲染器，附脚手架命令。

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

- 模型生成 IUI 标记，渲染器流式转为交互界面，无预建组件目录
- UI SDK 提供 55 个组件行为，DESIGN.md 令牌同时驱动渲染器与系统提示
- checkMarkup/repairMessage 服务端校验并自动修复模型输出
- 同一标记五种框架渲染器：React/Vue/Svelte/Solid/Web Components

## 适用场景

- 为 agent 应用生成可交互的数据面板与工作台界面
- 在自己的产品中接入模型驱动的动态 UI 渲染
- 通过 DESIGN.md 让模型按指定设计系统产出界面

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: The model writes MDX-like markup; the renderer turns that stream into a live interface. UI SDK gives the behavior of
> L76: Scaffold a Vite + React app that already has the prompt, stream, checker and repair loop:
> L100: There is a renderer for each framework UI SDK supports. Each takes the same props, and each is installed with the 

## 星数曲线

```mermaid
xychart-beta
    title "wzc520pyfm/open-intelligent-ui 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 1098
    line [4, 67, 82, 132, 200, 242, 304, 355, 403, 472, 587, 621, 635, 646, 664, 674, 687, 714, 733, 742, 759, 778, 790, 999]
```

2026-11-28 4 → 2026-12-24 999（+995）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1a0e1b140c7f` · [字段定义](../../DATASET.md)*
