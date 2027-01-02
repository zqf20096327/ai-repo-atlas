# dataforseo/mcp-server-typescript

⭐ 278 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/dataforseo/mcp-server-typescript) · [官网](http://dataforseo.com/) · 组织维护

**供 LLM agent 浏览 DataForSEO 文档并发起 API 请求的 MCP 服务器**

DataForSEO 官方 v3 MCP 服务器与 CLI 二合一包：默认以 stdio 启动 MCP 服务器，可切换 HTTP 传输（端口 3000），供 Cursor、Claude Desktop 等 MCP 客户端连接。提供 4 个工具：文档索引/分区/搜索与带认证的 API 请求；同一二进制亦可作 CLI 使用。认证支持 OAuth 2.0（HTTP 默认）与 API 登录/密码环境变量回退；文档响应缓存 24 小时，支持按端点路径配置返回字段过滤。上一代 v2 服务器已弃用。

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

- MCP stdio（默认）/HTTP 双传输，另含 docs 与 request 两个 CLI 命令
- OAuth 2.0 开箱即用（RFC 9728 Protected Resource metadata），环境变量认证回退
- 文档响应 24 小时缓存；可按 API 端点路径配置字段过滤
- 提供公开远程 MCP 服务器 URL（mcp.dataforseo.com）与 Cloudflare Worker 构建路径

## 适用场景

- 让 MCP 客户端内的 LLM agent 检索 DataForSEO API 文档并代为调用接口
- 在 CLI 中浏览 SERP API 等分区文档并获取多语言代码示例
- 自托管本地服务器并按端点裁剪 API 响应字段以控制上下文体积

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: MCP server and CLI for LLM agents to browse DataForSEO API documentation and make authenticated API requests. By def
> L49: The same tool implementations power both the MCP server and the CLI. One binary serves both modes; MCP is the defau

## 星数曲线

```mermaid
xychart-beta
    title "dataforseo/mcp-server-typescript 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 261 --> 279
    line [262, 263, 264, 265, 266, 267, 268, 269, 270, 271, 272, 273, 275, 276, 277, 278, 278]
```

2026-12-04 262 → 2027-01-02 278（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `64069f0b0b9f` · [字段定义](../../DATASET.md)*
