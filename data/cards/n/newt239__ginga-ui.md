# newt239/ginga-ui

⭐ 40 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/newt239/ginga-ui) · [官网](https://ginga-ui.vercel.app) · 个人维护

**React UI 组件库：用 LLM 按内容或提示生成主题样式**

面向 React/Next.js 的 UI 组件库，提供约 28 个组件（Button、Dialog、Table 等）。组件样式基于网页内容或用户提示词由 LLM 生成，主题通过 ThemeClient 类（基于 Vercel AI SDK）产出 CSS 变量。支持 OpenAI/Google/Anthropic 云端模型，也支持浏览器内置的 Gemini Nano（无需 API key，首次下载数 GB 模型数据）。要求 React 18+，支持 Next.js、React Router v7、Vite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 组件设计基于网页内容或用户提示词，由 LLM 生成
- ThemeClient 支持显式指定 provider 与 model，默认模型自动选择
- provider: browser 可调用 Chrome/Edge 内置 Gemini Nano，无需 API key 与网络请求
- 生成的主题以 CSS 变量交付，含主色/副色的色阶变体

## 适用场景

- 给 React/Next.js 项目按站点内容自动生成配色主题
- 在不暴露 API key 的浏览器端用 Gemini Nano 生成主题
- 搭建需要按钮、对话框、表格等常规组件的界面

## 场景标签

 · 领域:前端开发/UI 组件

## 证据(README 行号)

> L8: **Ginga UI** is an UI component library for React. This libarary is using LLM to styling components. Components will
> L55: You can generate with your own theme by using `ThemeClient` class powered by Vercel AI SDK.
> L102: `provider: "browser"` runs Gemini Nano, the model shipped with Chrome and Edge. It needs no API key and no network

## 星数曲线

```mermaid
xychart-beta
    title "newt239/ginga-ui 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-12-07"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-07 39 → 2026-12-07 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `205559357559` · [字段定义](../../DATASET.md)*
