# docsector/docsector-reader

⭐ 21 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/docsector/docsector-reader) · [官网](https://docsector.com) · 组织维护

**文档渲染引擎：将 Markdown 构建为可导航的文档站并提供 AI 友好特性**

基于 Vue 3、Quasar v2 与 Vite 的文档渲染引擎，把 Markdown 内容渲染为带语法高亮、i18n、深浅主题与锚点导航的文档站，支持静态 SSR/SSG 部署为纯文件。AI 相关特性面向 LLM 与 agent 的内容分发与接入：复制页面为 Markdown、`.md` 后缀与 `Accept: text/markdown` 协商、llms.txt 生成、AI 爬虫识别与 robots.txt 白名单、可选 MCP 服务器与 WebMCP 浏览器工具，以及基于 Cloudflare AI Search 的可选文档助手面板。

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

- Copy Page 一键复制页面为原始 Markdown 供粘贴到 LLM
- 自动生成 MCP 服务器与 llms.txt/llms-full.txt 索引
- 对已知 AI 爬虫自动返回原始 Markdown 并生成 AI 友好 robots.txt
- 可选 AI 助手面板经内部同源端点接入 Cloudflare AI Search

## 适用场景

- 为开源项目构建支持多语言的文档站
- 让文档内容可被 LLM 与 agent 直接读取和检索
- 通过 MCP 为 Claude Desktop、VS Code 等接入文档

## 场景标签

 · 领域:开发者工具/文档构建

## 证据(README 行号)

> L5:  A documentation rendering engine built with Vue 3, Quasar v2 and Vite with AI features.
> L14: Transform Markdown content into beautiful, navigable documentation sites — with i18n, syntax highlighting, OS-aware
> L36: - 🔌 **MCP Server** — Auto-generated MCP server at `/mcp` for AI assistant integration (Claude Desktop, VS Code, etc

## 星数曲线

```mermaid
xychart-beta
    title "docsector/docsector-reader 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-21 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `193e66fdd2ee` · [字段定义](../../DATASET.md)*
