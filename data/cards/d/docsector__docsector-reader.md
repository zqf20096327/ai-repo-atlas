# docsector/docsector-reader

⭐ 21 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/docsector/docsector-reader) · [官网](https://docsector.com) · 组织维护

**文档渲染引擎：把 Markdown 变成对 LLM 与 agent 友好的文档站**

基于 Vue 3、Quasar v2 与 Vite 的文档渲染引擎，将 Markdown 转为可导航的文档站点，提供 i18n、语法高亮、主题切换与锚点导航。AI 相关机制包括：页面一键复制为 Markdown、`.md` 后缀与 `Accept: text/markdown` 内容协商、对已知 AI 爬虫返回原始 Markdown、自动生成 llms.txt、在 `/mcp` 自动生成 MCP 服务器（供 Claude Desktop、VS Code 接入）、可选的 Cloudflare AI Search 问答面板、WebMCP 浏览器工具与 agent 技能发现索引。面向需要发布对 AI 与 agent 友好文档的文档作者与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动生成 llms.txt / llms-full.txt 与 `.md` 内容协商，供 LLM 读取文档
- 自动生成 MCP 服务器（`/mcp`）供 Claude Desktop、VS Code 等接入
- 识别 GPTBot、ClaudeBot 等 AI 爬虫并返回原始 Markdown
- 提供 WebMCP 浏览器工具与 agent 技能发现索引

## 适用场景

- 为开源项目构建 LLM 与 agent 可直接读取的文档站
- 让文档内容可被 Claude Desktop、VS Code 通过 MCP 检索
- 多语言文档站的静态 SSR/SSG 发布

## 场景标签

 · 领域:开发者工具/文档

## 证据(README 行号)

> L5:  A documentation rendering engine built with Vue 3, Quasar v2 and Vite with AI features.
> L14: Transform Markdown content into beautiful, navigable documentation sites — with i18n, syntax highlighting, OS-aware
> L37: - 🔌 **MCP Server** — Auto-generated MCP server at `/mcp` for AI assistant integration (Claude Desktop, VS Code, etc

## 星数曲线

```mermaid
xychart-beta
    title "docsector/docsector-reader 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-02 21 → 2026-12-31 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2a9a7575893d` · [字段定义](../../DATASET.md)*
