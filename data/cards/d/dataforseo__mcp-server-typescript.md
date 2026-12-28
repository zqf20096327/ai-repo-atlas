# dataforseo/mcp-server-typescript

⭐ 275 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/dataforseo/mcp-server-typescript) · [官网](http://dataforseo.com/) · 组织维护

**让 LLM agent 浏览 DataForSEO API 文档并调用的 MCP 服务器**

DataForSEO 官方提供的 MCP 服务器与 CLI，供 LLM agent 读取 SEO API 文档并发起带鉴权的 API 请求。同一二进制支持 MCP stdio（默认）、MCP HTTP 与 CLI 三种模式，提供 docs_index/docs_search/api_request 等工具；HTTP 模式默认启用 OAuth 2.0，CLI 与 stdio 使用登录/密码环境变量；文档响应缓存 24 小时，支持按端点路径的响应字段裁剪配置，可部署为 Node 服务或 Cloudflare Worker，另提供公开远程 MCP 地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一二进制提供 MCP stdio/HTTP 与 CLI 双模式
- 四个 MCP 工具：文档索引、分区、文档抓取与鉴权 API 请求
- OAuth 2.0 开箱即用，登录/密码作为回退
- 按 API 端点路径配置响应字段裁剪，文档缓存 24 小时

## 适用场景

- 让 MCP 客户端直接查 DataForSEO API 文档并发起请求
- 通过 CLI 浏览 SERP API 等接口的端点与代码示例
- 自托管 HTTP MCP 服务器或部署到 Cloudflare Worker

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: MCP server and CLI for LLM agents to browse DataForSEO API documentation and make authenticated API requests. By def
> L53: - MCP stdio — default when no CLI command is passed
> L119: `api_request` uses `.ai` paths by default. Set `noAiMode` to `true` in MCP requests, or pass `--no-ai-mode` in the

## 星数曲线

```mermaid
xychart-beta
    title "dataforseo/mcp-server-typescript 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28"]
    y-axis "stars" 261 --> 276
    line [262, 263, 264, 265, 266, 267, 268, 269, 270, 271, 272, 273, 275, 275]
```

2026-11-29 262 → 2026-12-28 275（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e11ddf72fa1a` · [字段定义](../../DATASET.md)*
