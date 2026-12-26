# docsector/docsector-reader

⭐ 21 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/docsector/docsector-reader) · [官网](https://docsector.com) · 个人维护

**面向文档站的 Markdown 渲染引擎，带 AI 友好特性**

基于 Vue 3、Quasar v2 与 Vite 的文档渲染引擎：将 Markdown 构建为可导航的文档站点，支持 i18n、语法高亮、OS 自适应明暗主题、锚点导航、Mermaid/KaTeX、SSR/SSG 输出。AI 相关特性包括：页面复制为原始 Markdown、`.md` 后缀与 `Accept: text/markdown` 内容协商、面向 LLM 爬虫的 robots.txt 与原始 Markdown 响应、llms.txt 自动生成、可选 MCP Server、Cloudflare AI Search 驱动的文档助手面板。适合需要让文档内容可被 AI 工具读取的文档作者与维护者。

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

- 一键复制页面为原始 Markdown，URL 追加 .md 直接查看纯文本
- 自动生成 llms.txt / llms-full.txt 与多语言 sitemap
- 可选自动生成的 MCP Server（/mcp），支持 Claude Desktop、VS Code 等接入
- SSR/SSG 静态部署为纯文件，无需 Node 服务器

## 适用场景

- 为自己的开源项目构建多语言文档站点
- 让文档站内容可被 LLM 爬虫与 agent 工具读取
- 在文档内嵌 AI 问答助手面板

## 场景标签

 · 领域:开发者工具/文档渲染

## 证据(README 行号)

> L5:  A documentation rendering engine built with Vue 3, Quasar v2 and Vite with AI features.
> L16: ## 🤖 AI-Friendly Features
> L37: - 🔌 **MCP Server** — Auto-generated MCP server at `/mcp` for AI assistant integration (Claude Desktop, VS Code, etc

## 星数曲线

```mermaid
xychart-beta
    title "docsector/docsector-reader 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `34d7f4272da8` · [字段定义](../../DATASET.md)*
