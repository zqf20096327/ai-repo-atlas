# portdeveloper/docusaurus-plugin-copy-page-button

⭐ 20 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/portdeveloper/docusaurus-plugin-copy-page-button) · [官网](https://www.npmjs.com/package/docusaurus-plugin-copy-page-button) · 个人维护

**给 Docusaurus 文档站加“复制页面”按钮，一键提取 Markdown 供 AI 工具使用**

一个 Docusaurus 插件，在文档页自动注入“Copy page”按钮，将页面内容提取为干净的 Markdown，供粘贴到 ChatGPT、Claude、Perplexity、Gemini 等 AI 工具。支持侧边栏/文章顶部/自定义三种放置方式，或手动渲染 React 组件；可配置下拉动作（复制、预览、直开各 AI 工具、MCP 安装链接）；可生成 .md 静态路由或指向已有 llms.txt 式 Markdown URL；提供标签本地化与自定义样式、交互事件追踪。npm 安装，零配置即可运行。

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

- 自动注入“Copy page”按钮，提取页面内容为 Markdown
- 提供 Open in ChatGPT/Claude/Perplexity/Gemini 直达链接
- 可为每页生成 .md 静态路由或配置 markdownUrl 指向已有 Markdown
- 支持 MCP 服务器配置时生成 Cursor/VS Code 安装链接与 JSON 复制

## 适用场景

- 让读者一键把文档页面作为上下文发给 AI 助手
- 私有文档站隐藏 AI 跳转链接、仅保留复制功能
- 通过事件统计文档页 AI 复制按钮的使用频率

## 场景标签

 · 领域:开发者工具/文档

## 证据(README 行号)

> L14: A lightweight Docusaurus plugin that adds a "Copy page" button to your documentation site. Perfect for developers w
> L79: - 📋 **Copy page as markdown** - Clean page content extraction
> L81: - 🤖 **AI integration** - Direct "Open in ChatGPT", "Open in Claude", "Open in Perplexity", and "Open in Gemini" but

## 星数曲线

```mermaid
xychart-beta
    title "portdeveloper/docusaurus-plugin-copy-page-button 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-04 19 → 2027-01-02 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f87d1a7a91f1` · [字段定义](../../DATASET.md)*
