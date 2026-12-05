# Shelpuk-AI-Technology-Consulting/kindly-web-search-mcp-server

⭐ 407 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Shelpuk-AI-Technology-Consulting/kindly-web-search-mcp-server) · [官网](https://www.shelpuk.com) · 组织维护

**为 AI 编程工具提供网络搜索与全文内容获取的 MCP 服务器**

面向 Claude Code、Codex、Cursor 等 AI 编程代理的 MCP 服务器，提供 web_search 与 get_content 两个工具。通过专用 API（StackExchange、GitHub Issues/Discussions、Wikipedia、arXiv）以 LLM 优化格式返回完整问答内容，其他 URL 经无头 Chromium 实时解析，单次调用即返回问题与答案全文，无需二次抓取。搜索后端支持 Serper、SerpBase、Tavily、SearXNG、Sofya、You.com、Serply 等多提供方并按优先级回退。需 Python 3.13+ 与 Chromium 系浏览器；经 uvx 从 git 仓库运行。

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

- web_search/get_content 单次调用返回页面完整内容（问答、评论、代码片段）
- 对 StackExchange、GitHub Issues、arXiv、Wikipedia 有专用结构化处理器
- 支持 7+ 搜索提供方按优先级回退，含可自托管的 SearXNG
- 无头浏览器前先尝试 Markdown 快速路径，减少浏览器启动

## 适用场景

- 让 AI 编程助手在调试时读取 StackOverflow 完整回答与评论
- 代理内直接读取 GitHub Issue、arXiv 论文正文与 Wikipedia 内容
- 团队为 AI 编码代理接入可配置多后端的搜索能力

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: Works with **Claude Code**, **Codex**, **Antigravity**, **Cursor**, **Windsurf**, and any agent that supports skills
> L97: - `web_search(query, num_results=3)` → top results with `title`, `link`, `snippet`, and `page_content` (Markdown, b
> L130: - A search provider (priority order): `SERPER_API_KEY` (recommended) → `SERPBASE_API_KEY` (SerpBase, Google result

## 星数曲线

```mermaid
xychart-beta
    title "Shelpuk-AI-Technology-Consulting/kindly-web-search-mcp-server 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 400 --> 408
    line [403, 401, 402, 404, 405, 406, 407, 405, 406, 407, 407]
```

2026-11-02 403 → 2026-12-05 407（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0b457afae484` · [字段定义](../../DATASET.md)*
