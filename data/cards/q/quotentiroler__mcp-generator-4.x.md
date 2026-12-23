# quotentiroler/mcp-generator-4.x

⭐ 24 · Python · Apache-2.0 · 推送 2026-11-13 · [GitHub](https://github.com/quotentiroler/mcp-generator-4.x) · [官网](https://quotentiroler.github.io/mcp-generator-4.x/) · 个人维护

**为开发者从 OpenAPI 规格生成 FastMCP 4.x 服务器**

读取 OpenAPI 3.0/3.1 或 Swagger 2.0 规格文件，生成 FastMCP 服务器 Python 包，将每个 API 操作暴露为 MCP 工具。生成物包括按 API tag 划分的子服务器、类型化 API 客户端、认证与日志中间件、运行时配置文件、Dockerfile 和 pytest 测试套件。需 Python 3.11+，纯 Python 实现无需 Java/Node.js 运行时；支持 STDIO 与 Streamable HTTP 传输，可选 JWT/OAuth2 认证、存储缓存、OpenAPI Overlay、A2A 适配器等开关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OpenAPI/Swagger 规格生成带类型化客户端的 MCP 服务器
- 每个 OpenAPI tag 生成一个子服务器，挂载在命名空间下
- 支持 STDIO 与 Streamable HTTP 传输及令牌转发
- 可选生成存储、缓存、MCP Apps、Overlay、A2A 适配器

## 适用场景

- 把已有 REST API 快速暴露为 MCP 工具供模型调用
- 为多个内部 API 批量生成可测试的 MCP 服务器
- 按 tag 组织大规模 API 的 MCP 工具命名空间

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: MCP Generator reads an OpenAPI 3.0, OpenAPI 3.1 or Swagger 2.0 specification (JSON or YAML)
> L10: and writes a FastMCP server that exposes each API
> L13: Dockerfile and a test suite. Generated servers target FastMCP 4 by default and FastMCP 3 with

## 星数曲线

```mermaid
xychart-beta
    title "quotentiroler/mcp-generator-4.x 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-24 24 → 2026-12-23 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `f8df16b5ec68` · [字段定义](../../DATASET.md)*
