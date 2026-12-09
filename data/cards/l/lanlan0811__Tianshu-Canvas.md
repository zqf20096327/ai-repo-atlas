# lanlan0811/Tianshu-Canvas

⭐ 5 · JavaScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/lanlan0811/Tianshu-Canvas) · [官网](https://lanlan0811.github.io/Tianshu-Canvas) · 个人维护 · 中文 README

**天枢插件：AI 生成前端原型上画布，批注返修可落地**

天枢（Tianshu Harness）的画布设计插件：AI 生成自包含 HTML 原型写入 React Flow 无限画布，浏览器中平移缩放查看，节点内以 iframe 渲染。用户可选中元素批注、让 AI 按 xpath 定点回写；内置 11 套设计风格与 32 个页面原型，支持自定义设计系统、从 shadcn/AntD 主题导入、23 种声明式交互、多页互链导出，以及契约/可访问性/视觉回归等 Design CI 检查与交付闸门。安装依赖天枢插件中心，画布在本地浏览器打开，PNG 导出需系统有 Chrome/Edge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成 HTML 原型写入无限画布，选中元素批注后按 xpath 定点回写
- 11 套内置设计风格，支持从现有 HTML/仓库主题反抽取自定义设计系统
- 23 种声明式页面交互无需手写 JS，多页真实互链可导出为完整站点
- Design CI 提供可访问性、视觉回归、反 slop 检查与 fail-closed 交付闸门

## 适用场景

- 让 AI 快速产出可交互的落地页/后台原型并逐轮批注返修
- 团队锁定统一设计风格后批量产出页面并跑交付检查
- 把现有 shadcn/AntD 主题导入成设计系统再做新页面
- 导出多页静态站点或转成 React/Tailwind 代码进入现有工程

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L13: 天枢（Tianshu）插件：把**前端设计原型**写入一块可平移缩放的**无限画布**。
> L46: AI 先打开画布、整理内容简报，使用相同文案和素材展示两个在构图、排版与叙事上不同的首屏。
> L125: 2. 让天枢生成原型 HTML，并直接内联传给 `canvas_upsert_page`（只存放在 `.tianshu-canvas/pages/`，不会在工作区产生其他文件夹）。

## 星数曲线

```mermaid
xychart-beta
    title "lanlan0811/Tianshu-Canvas 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-04 5 → 2026-12-09 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `4a604c5b2d3a` · [字段定义](../../DATASET.md)*
