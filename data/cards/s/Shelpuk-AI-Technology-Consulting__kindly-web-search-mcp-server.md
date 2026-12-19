# Shelpuk-AI-Technology-Consulting/kindly-web-search-mcp-server

⭐ 408 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Shelpuk-AI-Technology-Consulting/kindly-web-search-mcp-server) · [官网](https://www.shelpuk.com) · 组织维护

**给 AI 编码工具提供网页搜索与全文内容获取的 MCP 服务器**

以 MCP 服务器形式运行，向 Claude Code、Codex、Cursor 等编码代理提供两个工具：web_search 返回带 page_content 的搜索结果，get_content 返回任意 URL 的 Markdown 正文。对 StackExchange、GitHub Issues/Discussions、Wikipedia、arXiv 走专用 API 处理器，其余 URL 经 Markdown 快速探测后回退到无头 Chromium 抓取。搜索需配置 Serper、Tavily、SearXNG 等任一提供商的 key；运行需 Python 3.13+ 与本机 Chromium 系浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- web_search 与 get_content 两个 MCP 工具，单次调用返回完整正文
- StackExchange/GitHub/Wikipedia/arXiv 走专用 API 的内容解析链
- 支持 Serper、SerpBase、Tavily、SearXNG、You.com 等多个搜索后端与回退顺序
- 通过 uvx 从 Git 仓库直接运行，支持 HTTP/SOCKS 代理环境变量

## 适用场景

- 让 AI 编码代理搜索并读到完整的 StackOverflow 问答内容
- 调试时获取 GitHub Issue 全部评论与讨论
- 检索 arXiv 论文全文而非仅摘要
- 接入自托管 SearXNG 作为搜索后端

## 场景标签

`编码 Agent` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Web search + robust content retrieval for AI coding tools.**
> L7: Works with **Claude Code**, **Codex**, **Antigravity**, **Cursor**, **Windsurf**, and any agent that supports skills
> L97: - `web_search(query, num_results=3)` → top results with `title`, `link`, `snippet`, and `page_content` (Markdown, b

## 星数曲线

```mermaid
xychart-beta
    title "Shelpuk-AI-Technology-Consulting/kindly-web-search-mcp-server 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-19"]
    y-axis "stars" 404 --> 409
    line [405, 406, 407, 405, 406, 407, 408, 408]
```

2026-11-20 405 → 2026-12-19 408（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `27b00ad7219b` · [字段定义](../../DATASET.md)*
