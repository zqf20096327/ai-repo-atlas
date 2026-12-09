# valentineRutto/StreamMarkdownComposeLibrary

⭐ 6 · Kotlin · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/valentineRutto/StreamMarkdownComposeLibrary) · 个人维护

**Android 开发者的流式 Markdown Compose 渲染库**

面向 Jetpack Compose 的流式 Markdown 渲染 Kotlin 库，发布于 Maven Central。将逐块到达的文本（如 AI 生成的响应）解析为不可变 Markdown 块并增量更新 Compose UI；同时提供 Flow 流与完整字符串两套 API。支持块级元素（表格、任务列表、未闭合代码围栏）、行内格式、可替换的代码高亮器、Material 3 主题定制、链接点击与错误/完成回调。要求 minSdk 24、Kotlin 2.2.10+，流式消费需应用提供 Flow<String>。图片、LaTeX、Mermaid 等为计划功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Flow<String> 流式与完整字符串双 API，流式安全解析未闭合围栏与格式
- 原生 Jetpack Compose 渲染，无 WebView
- 可替换 CodeHighlighter，内置 12 种语言家族的正则高亮
- 危险 HTML（script/iframe 等）被移除而非渲染

## 适用场景

- 在 Android 聊天应用里流式渲染 LLM 回复
- 展示已保存的聊天历史 Markdown 消息
- 自定义代码高亮配色与主题样式

## 场景标签

 · 领域:移动开发/UI 组件库

## 证据(README 行号)

> L6: A lightweight, streaming Markdown renderer for Jetpack Compose and native Android applications.
> L8: StreamMarkdownCompose turns incremental text—such as AI-generated responses—into structured, styled Compose UI. It s
> L45: StreamMarkdownCompose is built for text that arrives a chunk at a time. It maintains the complete streamed response
> L59: - Render streaming AI or chat responses naturally in Android apps

## 星数曲线

```mermaid
xychart-beta
    title "valentineRutto/StreamMarkdownComposeLibrary 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-04 5 → 2026-12-09 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d916490ed495` · [字段定义](../../DATASET.md)*
