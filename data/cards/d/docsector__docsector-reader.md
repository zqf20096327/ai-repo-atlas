# docsector/docsector-reader

⭐ 21 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/docsector/docsector-reader) · [官网](https://docsector.com) · 组织维护

**面向开发者的 Markdown 文档站点引擎，内置 AI 友好特性**

基于 Vue 3、Quasar v2 与 Vite 的文档渲染引擎，将 Markdown 转为可导航的文档站点，提供 i18n、语法高亮、深浅色主题、锚点导航、SSR/SSG 构建、Mermaid 图表与 KaTeX 公式渲染等。AI 相关部分包括：页面一键复制为 Markdown、`Accept: text/markdown` 协商返回、llms.txt 生成、MCP 服务器、WebMCP 浏览器工具、针对已知 AI 爬虫的识别与放行，以及可选的基于 Cloudflare AI Search 的文档助手面板。以 npm 包形式发布。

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

- 自动生成 MCP 服务器与 llms.txt/llms-full.txt，供 AI 助手接入
- Markdown 内容协商：AI 爬虫与 `.md` 请求获得原始 Markdown
- 可选的 Cloudflare AI Search 支持的文档助手面板
- i18n、SSR/SSG、Mermaid、KaTeX 等文档渲染能力

## 适用场景

- 为自己的开源项目搭建多语言文档站点
- 让 AI 爬虫与 agent 直接读取站点的 Markdown 原文
- 通过 MCP 让 Claude Desktop、VS Code 等查询文档内容

## 场景标签

 · 领域:开发工具/文档

## 证据(README 行号)

> L5:  A documentation rendering engine built with Vue 3, Quasar v2 and Vite with AI features.
> L16: ## 🤖 AI-Friendly Features
> L37: - 🔌 **MCP Server** — Auto-generated MCP server at `/mcp` for AI assistant integration (Claude Desktop, VS Code, etc

## 星数曲线

```mermaid
xychart-beta
    title "docsector/docsector-reader 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-25 21 → 2026-12-24 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `76334833fef3` · [字段定义](../../DATASET.md)*
