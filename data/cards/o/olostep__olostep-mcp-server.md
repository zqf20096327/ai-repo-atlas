# olostep/olostep-mcp-server

⭐ 25 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/olostep/olostep-mcp-server) · [官网](https://www.olostep.com/integrations/mcp-server) · 组织维护

**面向 MCP 兼容 AI agent 的网页抓取/搜索服务器**

Olostep 官方的 Model Context Protocol 服务器，为 MCP 兼容的 AI agent 提供实时网页抓取、爬取、批量提取与搜索能力。提供 7 个工具：网页抓取（HTML/Markdown/JSON/文本）、网页搜索、带引用的 AI Answers、最多 10 万 URL 的批量抓取、自主爬站、URL 发现映射与批结果查询。可通过托管端点（OAuth 或 API key）、Docker 镜像或 npx/npm 运行；需要 Olostep API key，按请求计费。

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

- 7 个 MCP 工具：抓取、搜索、AI Answers、批量抓取、爬取、URL 映射、结果查询
- 批量抓取单批最高 10 万 URL，支持国家定向路由与 JS 渲染等待配置
- 提供托管远程端点与本地 Docker/npx 两种运行方式
- 覆盖 Cursor、Claude Desktop/Code、Gemini CLI、VS Code 等客户端配置示例

## 适用场景

- 让 MCP 兼容 agent 实时抓取并读取网页内容
- 为 LLM 流水线批量提取结构化网页数据
- 通过自然语言搜索获取带引用的 AI 回答

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: Olostep is web data infrastructure for AI agents and enterprise AI workflows. Its APIs provide live web search, scra
> L11: Use the hosted server at `https://mcp.olostep.com/mcp` (sign in with OAuth, or use an API key), or run it locally w
> L37: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "olostep/olostep-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-27 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0c3028ecc7e6` · [字段定义](../../DATASET.md)*
