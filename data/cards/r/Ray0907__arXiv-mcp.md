# Ray0907/arXiv-mcp

⭐ 17 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/Ray0907/arXiv-mcp) · 个人维护

**给 LLM 客户端提供 arXiv 论文搜索与全文读取的 MCP server**

基于 Model Context Protocol 的服务器，通过官方 arXiv API 提供论文检索：支持按查询、作者、分类、日期过滤，分页与字段级高级搜索；可获取论文元数据、批量 ID 查询、导出 BibTeX 引用；通过 arxiv:// MCP 资源链接读取全文（经 Jina Reader 获取 HTML 渲染或 PDF，含进程内缓存），支持按标题/章节/固定块读取，并经 Semantic Scholar 提供参考文献与引用发现。面向使用支持 MCP 的 LLM 客户端（Claude、ChatGPT、pi、Antigravity CLI）的科研与开发用户。请求按 arXiv API 速率要求限速，语义学者 API key 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- search/search_advanced 支持查询、作者、分类、日期过滤与分页
- get_content 返回服务器托管的 arxiv:// 资源链接，全文经 Jina Reader 读取并按进程缓存
- export_bibtex 生成基于 API 元数据的 UTF-8 BibTeX，不虚构引用文本
- get_references/get_citations 经 Semantic Scholar 提供引用图查询

## 适用场景

- 让支持 MCP 的客户端搜索并阅读 arXiv 论文
- 批量获取论文元数据并导出 BibTeX 引用
- 追踪某篇论文的参考文献与被引情况
- 按分类浏览近期新论文

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # arXiv MCP Server
> L3: A Model Context Protocol (MCP) server that provides arXiv paper search and retrieval capabilities. This server enabl

## 星数曲线

```mermaid
xychart-beta
    title "Ray0907/arXiv-mcp 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3017df3954b0` · [字段定义](../../DATASET.md)*
