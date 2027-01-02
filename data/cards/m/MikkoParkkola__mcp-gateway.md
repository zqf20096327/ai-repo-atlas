# MikkoParkkola/mcp-gateway

⭐ 102 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/MikkoParkkola/mcp-gateway) · [官网](https://mikkoparkkola.github.io/mcp-gateway/) · 个人维护

**MCP 网关：聚合多后端工具为固定小工具集，控制上下文开销**

单个 Rust 二进制，运行在 AI 客户端与其工具之间：将 MCP 服务器与 REST API 聚合在网关后，客户端只见 9-17 个元工具（gateway_search_tools / gateway_invoke），按需检索并调用后端工具，使连接大量服务器时上下文占用保持固定。支持从 Claude Desktop/Cursor/Zed 等客户端配置自动导入、内置 48 个预注册服务器、OpenAPI 导入（110+ 内置能力）、每用户身份传递、热重载、熔断与限流。自身不做 chat-completions 或 embeddings 代理，模型调用仍由连接的客户端执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将全部工具目录收敛为固定元工具面，搜索后按需调用
- setup wizard 自动扫描并导入已有 MCP 服务器配置，写入客户端配置并备份回滚
- YAML/OpenAPI 导入 REST API，110+ 能力内置
- 热重载后端与配置，带熔断、重试、限流、健康检查

## 适用场景

- 把分散在多个 MCP 服务器的工具聚合到一个网关统一管理
- 客户端接入大量工具时控制上下文窗口占用
- 将自有 REST API 快速暴露给 AI agent 调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: MCP Gateway is a single Rust binary that sits between an AI client and all of its tools. Connect MCP servers and RE
> L190: MCP Gateway is a tool and capability **router**. It routes MCP tool, resource, and prompt traffic to backend MCP s
> L192: It is not a chat-completions or embeddings proxy. When a backend asks for `sampling/createMessage`, the connected 

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/mcp-gateway 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 90 --> 103
    line [92, 91, 92, 94, 95, 96, 97, 99, 101, 102, 102]
```

2026-12-04 92 → 2027-01-02 102（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `19ee6dc9ab1f` · [字段定义](../../DATASET.md)*
