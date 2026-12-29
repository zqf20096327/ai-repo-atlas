# zoharbabin/web-researcher-mcp

⭐ 108 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zoharbabin/web-researcher-mcp) · [官网](https://zoharbabin.com/web-researcher-mcp/) · 个人维护

**本地运行的 MCP 服务器：让 AI 搜索网页并核验每条引用**

以 MCP 服务器形式提供的本地研究工具：AI 客户端（Claude、Cursor、VS Code、Codex 等）可通过它执行 37 个工具，包括网页与一手来源搜索（SEC 文件、法院记录、专利、临床试验、论文全文）、整页读取（PDF/Word/YouTube 字幕）、引用核验与参考文献审计、跨会话研究记忆与导出（APA/BibTeX 等）。默认用 DuckDuckGo 免 API key，更多搜索源需配置 key。提供 uvx/Homebrew/安装脚本/PyPI 多种安装方式，二进制预编译，无需 Go 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个 MCP 工具：搜索、整页抓取、引用核验、参考文献审计、深度研究
- verify_citation/audit_bibliography 检查来源存在性、是否撤稿、链接有效性
- 默认 DuckDuckGo 无需 API key，多搜索引擎互为备份
- 提供 Python SDK 与同步封装，支持会话恢复与报告导出

## 适用场景

- 为 court filings、论文、客户报告核验每条引用真实存在
- 搜索 SEC 文件、专利、临床试验等一手来源
- 让 AI 读取自己浏览器已登录的页面内容
- 对 AI 生成的推荐清单做利益冲突与死链审计

## 场景标签

`科研工具` `网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L22:  web-researcher-mcp MCP server
> L110: Works with Claude, Claude Desktop, Cursor, VS Code, Codex, Gemini CLI, and any AI assistant that supports MCP.

## 星数曲线

```mermaid
xychart-beta
    title "zoharbabin/web-researcher-mcp 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-29"]
    y-axis "stars" 76 --> 112
    line [79, 81, 99, 101, 102, 106, 107, 108, 109, 108, 108]
```

2026-11-30 79 → 2026-12-29 108（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `a33bd94e47b3` · [字段定义](../../DATASET.md)*
