# wzc520pyfm/open-intelligent-ui

⭐ 1,764 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wzc520pyfm/open-intelligent-ui) · [官网](https://open-intelligent-ui.pages.dev) · 个人维护 · 中文 README

**开发者框架：LLM 基于设计文档流式生成实时 UI**

面向前述前端/全栈开发者的生成式 UI 框架：模型按系统提示书写 IUI 标记语言，渲染器将流式输出转为实时界面。UI SDK 提供 55 个组件的行为，DESIGN.md 设计令牌转为 CSS 变量并注入提示词；支持 React/Vue/Svelte/Solid/Web Components 五种渲染器，内置 checkMarkup/repairMessage 的输出校验与自动修复循环。运行需 Node 22+ 与 pnpm，无目录式组件注册，模型自由布局但不执行任意 HTML/JS。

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

- 模型书写 IUI 标记，渲染器流式转为实时界面，无需组件目录
- DESIGN.md 令牌转 CSS 变量并进系统提示，换文件即换主题
- checkMarkup + repairMessage 服务端校验与自动修复循环
- 同一标记输出到 React/Vue/Svelte/Solid/Web Components 五种渲染器

## 适用场景

- 让 LLM Agent 在聊天中生成可交互的数据看板与工作台
- 为产品接入流式生成界面并带输出校验与修复
- 基于自定义 DESIGN.md 生成符合品牌设计的界面

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Intelligent Generative UI without a component catalog — the model builds pages on UI SDK and DESIGN.md.
> L9: The model writes MDX-like markup; the renderer turns that stream into a live interface. UI SDK gives the behavior of
> L86: npm install @open-intelligent-ui/react @open-intelligent-ui/core @ui-sdk/react @ui-sdk/core

## 星数曲线

```mermaid
xychart-beta
    title "wzc520pyfm/open-intelligent-ui 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1927
    line [132, 200, 242, 304, 355, 403, 472, 587, 621, 635, 646, 664, 674, 687, 714, 733, 742, 759, 778, 790, 999, 1455, 1533, 1584, 1616, 1651, 1764]
```

2026-12-02 132 → 2026-12-31 1,764（+1,632）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e743ce8c25e4` · [字段定义](../../DATASET.md)*
