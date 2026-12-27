# zoharbabin/web-researcher-mcp

⭐ 108 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zoharbabin/web-researcher-mcp) · [官网](https://zoharbabin.com/web-researcher-mcp/) · 个人维护

**本地运行的 MCP 网络研究服务器：搜索、读全文并核验引用**

以 MCP 服务器形式接入 Claude、Cursor、Codex 等 AI 客户端，提供 37 个工具：网页与学术搜索、SEC/法院/专利/临床试验等一手来源检索、整页读取（PDF、Office 文件、YouTube 字幕）、引用核验与参考文献审计、多步研究与会话恢复。默认用 DuckDuckGo 无需 API key，可选其他搜索提供商；登录页面经用户自行登录后读取。单二进制在本地运行，经 uvx、Homebrew、安装脚本或 .mcpb 分发。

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

- verify_citation / audit_bibliography 检查引用是否存在、被撤稿或死链
- 支持 SEC 文件、法院记录、专利、临床试验、经济数据等专用检索工具
- 多搜索引擎互为备份；可选 lenses 限制到信任来源
- 导出 APA/MLA/BibTeX/RIS/CSL-JSON，会话跨上下文保留

## 适用场景

- 为法律文书或论文核验每条引用的真实性
- 检索并读取一手来源（SEC 文件、判例、专利）
- 在客户端工作或新闻报道中保留可追溯的研究链路

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L22:  web-researcher-mcp MCP server
> L110: Works with Claude, Claude Desktop, Cursor, VS Code, Codex, Gemini CLI, and any AI assistant that supports MCP.
> L137: 37 tools organized by outcome — catch fake citations, cross-check models, track topics over time, search filings a

## 星数曲线

```mermaid
xychart-beta
    title "zoharbabin/web-researcher-mcp 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-27"]
    y-axis "stars" 76 --> 112
    line [79, 81, 99, 101, 102, 106, 107, 108, 109, 108, 108]
```

2026-11-28 79 → 2026-12-27 108（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d82d63956256` · [字段定义](../../DATASET.md)*
