# zhangpanda/gomcp

⭐ 14 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/zhangpanda/gomcp) · [官网](https://modelcontextprotocol.io) · 个人维护 · 中文 README

**Go 开发者构建 MCP 服务器的框架**

用于构建 Model Context Protocol 服务器的 Go 框架，定位为"Gin for MCP"。核心机制：通过 Go 结构体 mcp 标签自动生成 JSON Schema 并做参数校验；提供工具分组、版本注册、异步任务、YAML 热重载；中间件链覆盖日志/恢复/限流/OTel；内置 Bearer/API Key/Basic 认证与 RBAC。特色是三类一行导入适配器（Gin 路由、OpenAPI/Swagger、gRPC 服务），并附 MCP Inspector 调试 UI 与 mcptest 单测客户端。支持 stdio 与 Streamable HTTP/SSE 传输。需 Go ≥1.26。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构体 mcp 标签自动生成 JSON Schema 并做参数校验
- Gin / OpenAPI / gRPC 三种适配器一行导入现有服务
- 内置认证（Bearer/API Key/Basic）与 RBAC 工具分组
- stdio 与 Streamable HTTP/SSE 双传输，附 Inspector 调试 UI

## 适用场景

- 为 Claude Desktop/Cursor 等 MCP 客户端开发自定义工具服务器
- 把已有 Gin API 或 gRPC 服务一键暴露为 MCP 工具
- 需要认证、限流、版本化的生产级 MCP 服务部署

## 场景标签

 · 领域:开发框架/MCP 服务器构建

## 证据(README 行号)

> L20: GoMCP is a **framework** for building Model Context Protocol (MCP) servers — not just an SDK. Think of it as **"Gin
> L22: MCP is the open protocol that lets AI applications (Claude Desktop, Cursor, Kiro, VS Code Copilot) call external to

## 星数曲线

```mermaid
xychart-beta
    title "zhangpanda/gomcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6b22208eb806` · [字段定义](../../DATASET.md)*
