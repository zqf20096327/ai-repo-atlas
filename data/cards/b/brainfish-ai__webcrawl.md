# brainfish-ai/webcrawl

⭐ 17 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/brainfish-ai/webcrawl) · [官网](https://webcrawl.app) · 组织维护

**给 AI agent 提供本地网页搜索抓取的 CLI/MCP 工具**

Webcrawl 是一个本地网页抓取工具，通过 MCP server 和 Agent Skills（SKILL.md）接入 Claude Code、Cursor、Codex 等编码 agent，支持 search、scrape、map、crawl、monitor 等操作，目标覆盖网站/SPA、PDF/Office、YouTube、GitHub、ArXiv、CVE、商品、机票酒店、房产等垂直类别，输出 Markdown。本地引擎零 API key 运行，内置 impit TLS 伪装与本地 Chrome 渲染；也可切换到同引擎的 webcrawl.app 云端模式。另提供 8 个独立 Agent Skills（比价监控、求职情报、RAG 语料构建等）。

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

- 零 API key 本地运行：impit TLS 伪装抓取 + 本地 Chrome CDP 渲染
- 10 类可插拔 target 插件（web/pdf-office/youtube/github/arxiv/cve/shopping/travel/real-estate/llms-txt）
- 通过 MCP server 与 8 个 SKILL.md 技能接入各类编码 agent
- 本地与 webcrawl.app 云端共享同一 TypeScript 引擎

## 适用场景

- 让 Claude Code 查询 CVE 评分与受影响版本
- 把文档站爬成 Markdown 构建 RAG 语料
- 定时监控商品/票务/房产价格变动并推送提醒

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L32: To also register the `@webcrawl/mcp` server, so your agent can call the crawl, search and monitor tools directly:
> L127: Webcrawl Anything runs **out-of-the-box locally with zero API keys** using the built-in `impit` TLS-impersonated f

## 星数曲线

```mermaid
xychart-beta
    title "brainfish-ai/webcrawl 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-02 15 → 2026-12-13 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `386b9b900678` · [字段定义](../../DATASET.md)*
