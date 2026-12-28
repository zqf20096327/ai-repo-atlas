# brewkits/hyper_render

⭐ 29 · Dart · MIT · 推送 2026-12-27 · [GitHub](https://github.com/brewkits/hyper_render) · [官网](https://pub.dev/packages/hyper_render) · 个人维护

**Flutter 的单 RenderObject HTML/Markdown/Quill 渲染引擎**

面向 Flutter 开发者的富文本渲染引擎，将 HTML、Markdown 与 Quill Delta 在单个自定义 RenderObject 内排版，提供 CSS float、Flexbox/Grid、Ruby/Furigana 排版、跨节点无崩溃文本选择、虚拟化渲染与分页模式。内置默认开启的 XSS 消毒，支持从 Dart Stream 读取 LLM token 流并逐帧渲染，附 DevTools 扩展、截图导出与自定义标签插件 API。支持从 flutter_html 一行导入迁移；不执行 JavaScript、不支持 position:fixed 与 canvas。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 RenderObject 架构支持 CSS float 与跨标题/段落/表格的文本选择
- 从 Dart Stream 读取 Gemini/OpenAI/Claude/WebSocket 的 token 流实时渲染
- 默认开启 XSS 消毒，去除 <script>、on* 处理器与 javascript: URL
- 提供 339 个种子变异 fuzz 用例与 3 平台 golden 测试（共 2495 项通过）

## 适用场景

- 在 Flutter 应用中渲染含图文混排的文章页面
- AI 聊天界面中实时渲染流式 Markdown 回复
- 将现有 flutter_html 项目做替换迁移
- 电子书/阅读器的分页排版

## 场景标签

 · 领域:移动/跨端开发组件库

## 证据(README 行号)

> L5: **Single-`RenderObject` HTML, Markdown & Quill Delta layout engine for Flutter**
> L60: ## AI/LLM Real-Time Streaming
> L62: Render live streaming token feeds from **Google Gemini, OpenAI ChatGPT, Anthropic Claude**, or WebSocket backends w

## 星数曲线

```mermaid
xychart-beta
    title "brewkits/hyper_render 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-26 29 → 2026-12-28 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7eb80656a4af` · [字段定义](../../DATASET.md)*
