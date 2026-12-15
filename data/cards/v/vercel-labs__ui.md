# vercel-labs/ui

⭐ 9,004 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/vercel-labs/ui) · [官网](https://ui-sdk.dev) · 组织维护

**供 AI agent 驱动构建 UI 的无头组件行为库**

Vercel 维护的 UI SDK（beta）：将键盘导航、焦点、选中、弹层、拖放及所需 ARIA 等行为封装在 @ui-sdk/core 中，通过适配器支持 React、Vue、Svelte、Solid、Web Components 与 Angular 六种框架。组件由 createPopup、createSelection、createTypeahead 等行为组合定义，再用 createParts 在各框架渲染相同部件。面向让 agent 学习并生成这类组件的工作流，提供可通过 npx skills 安装的 agent 技能。当前处于 beta，API 与行为可能在正式发布前变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 行为层与框架解耦：core 提供 ARIA、键盘导航、焦点、弹层、拖放等行为
- 提供 React/Vue/Svelte/Solid/Web Components/Angular 六种适配器
- 提供 npx skills 安装的 ui-sdk 技能供 agent 使用
- npm 包安装，处于 beta 阶段并受 Vercel beta 条款约束

## 适用场景

- 让 agent 根据技能生成带完整可访问性行为的自定义组件
- 在多个前端框架中复用同一套 headless 组件行为
- 构建搜索框、弹层、列表选择等交互组件

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: A library of behaviors for agents to build and drive the next generation of user interfaces.
> L5: Keyboard navigation, focus, selection, dismissal, popups, drag and drop and the ARIA they need live in `@ui-sdk/core
> L21: Then give your agent the UI SDK skill:

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/ui 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 4911 --> 9376
    line [5283, 5530, 5833, 6116, 6274, 6414, 6535, 6812, 7487, 7639, 7780, 7874, 8006, 8161, 8301, 8460, 8587, 8643, 8690, 8751, 8852, 8912, 8957, 8986, 9004]
```

2026-11-16 5,283 → 2026-12-15 9,004（+3,721）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b4e7757c70bb` · [字段定义](../../DATASET.md)*
