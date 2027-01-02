# langfuse/langfuse-docs

⭐ 274 · MDX · MIT · 推送 2026-12-31 · [GitHub](https://github.com/langfuse/langfuse-docs) · [官网](https://langfuse.com/docs) · 组织维护

**Langfuse 官方文档站源码仓库：面向 LLM 应用开发者的文档**

langfuse.com 文档站的源码仓库，基于 Fumadocs 与 Next.js App Router 构建。内容包含文档站点的本地开发流程（Node.js 24 + pnpm）、Jupyter cookbook 笔记本的渲染与转换脚本、图片与视频资源管理规范。文档站提供面向 LLM 的特性：任意 URL 加 .md 后缀获取原始 Markdown、页面上的 Copy as Markdown 按钮，以及在 /api/mcp 提供 MCP Server（文档搜索、页面获取、概览三个工具），搜索与 AI 问答使用 Inkeep 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意文档 URL 加 .md 后缀返回原始 Markdown（编译时从 MDX 生成静态文件）
- /api/mcp 提供 MCP Server，含文档 RAG 搜索、页面获取、概览三个工具
- Python cookbook 以 Jupyter 笔记本维护，经脚本转换为 Markdown 渲染
- 文档站内嵌 Inkeep 搜索与 Ask AI 问答组件

## 适用场景

- 查阅 Langfuse 平台的文档与使用指南
- 通过 MCP Server 让 AI 工具检索 Langfuse 文档
- 把文档页面以 Markdown 形式粘贴到 ChatGPT/Claude/Cursor 中使用

## 场景标签

 · 领域:LLM 基础设施/文档

## 证据(README 行号)

> L5: Repo for langfuse.com. Built with Fumadocs and Next.js App Router.
> L84: 3. **MCP Server**: Model Context Protocol server at `/api/mcp` with three tools:
> L36: To render them within the documentation site, we convert them to markdown using `jupyter nbconvert`, move them to t

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-docs 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 258 --> 275
    line [259, 260, 262, 263, 264, 265, 266, 267, 268, 269, 270, 271, 273, 274, 274]
```

2026-12-03 259 → 2027-01-02 274（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `58f092ae34b6` · [字段定义](../../DATASET.md)*
