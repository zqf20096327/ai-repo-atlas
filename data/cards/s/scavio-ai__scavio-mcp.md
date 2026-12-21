# scavio-ai/scavio-mcp

⭐ 11 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/scavio-ai/scavio-mcp) · [官网](https://scavio.dev) · 组织维护

**给 AI agent 提供网络搜索与页面提取的 MCP 服务器**

以 MCP 服务器形式向 AI 客户端提供网页搜索、页面提取（Markdown/文本/HTML）、站点抓取、批量提取与公司信息补全能力，覆盖电商、社交、旅游、招聘、房地产等平台，共 2276 个工具（默认注册 146 个）。支持远程托管端点（OAuth 或 API key 认证）与本地 npx 运行两种方式，需 Node.js 20+ 与 scavio.dev 的 API key。工具按 credit 计费，失败请求不计费；平台集合可用 SCAVIO_PLATFORMS 环境变量按需加载以控制上下文占用。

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

- 远程 MCP 端点支持 OAuth 登录，无需复制 API key
- 2276 个工具覆盖 317 个平台，可通过环境变量控制加载集合以限制 token 占用
- Extract 提供 normal/advanced/ultra 三档渲染模式，仅对成功提取计费
- 提供 map、crawl、batch 等多页面批量操作

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端实时搜索网页与社交媒体内容
- 为 agent 提取任意网页为干净的 Markdown 文本
- 批量抓取整站页面用于数据收集
- 查询亚马逊、沃尔玛等电商平台的商品结构化数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: Scavio is a unified Web Search API and MCP server that gives AI agents web search, page extraction, and structured d
> L12: Connect directly to Scavio's remote MCP server without any local installation:
> L25: Prefer to run the server on your own machine? Use `npx` with no clone or build. The server runs over stdio and only

## 星数曲线

```mermaid
xychart-beta
    title "scavio-ai/scavio-mcp 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-21 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7e1f379ace2d` · [字段定义](../../DATASET.md)*
