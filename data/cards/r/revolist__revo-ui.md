# revolist/revo-ui

⭐ 138 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/revolist/revo-ui) · [官网](https://ui.rv-grid.com) · 组织维护

**面向数据密集型应用的多框架 UI 组件库**

以 @revolist/ui 包发布的前端组件库，提供日期/时间选择器、下拉与多选、图表、时间线、日历、PDF 查看器、AI 助手聊天等控件，覆盖 React、Vue、Angular、Svelte、Preact 及原生 TypeScript 六种使用方式，各框架适配器共享同一套组件实现。零运行时依赖、支持 tree-shaking 的 ESM，组件体积约 15.4 KiB gzip。通过 JSON 预设、主题令牌与 CSS parts 定制外观，提供 SSR 指南与 CDN 免构建用法。AI 部分仅为其中一个组件（聊天消息、提示与任务状态）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 React/Vue/Angular/Svelte/Preact/原生 TS 六种框架接入
- 零运行时依赖，组件+样式约 15.4 KiB gzip，支持按入口 tree-shaking
- JSON 预设与主题令牌定制，提供 SSR/水合指南与 CDN 免构建用法
- 提供日期工具入口 @revolist/ui/dates（UTC 运算、ISO 校验、时区格式化）

## 适用场景

- 为分析仪表盘搭建日期选择、图表、下拉筛选等控件
- 在多框架技术栈中复用同一套组件实现
- 在应用中嵌入 AI 聊天界面与 PDF 查看器
- 在 SSR 应用中按指南引入组件与初始 CSS

## 场景标签

 · 领域:前端开发/UI 组件库

## 证据(README 行号)

> L16: Revo UI (`@revolist/ui`) provides date and time pickers, dropdowns, charts, editable
> L105: - AI assistant — Chat messages, prompts, suggestions, and task states.

## 星数曲线

```mermaid
xychart-beta
    title "revolist/revo-ui 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 33 --> 155
    line [43, 50, 60, 69, 74, 85, 92, 94, 99, 108, 114, 117, 124, 127, 130, 133, 134, 136, 140, 143, 145, 133, 136, 138]
```

2026-11-10 43 → 2026-12-07 138（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `400bdb6703c5` · [字段定义](../../DATASET.md)*
