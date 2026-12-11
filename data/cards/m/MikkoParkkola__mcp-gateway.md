# MikkoParkkola/mcp-gateway

⭐ 94 · Rust · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/MikkoParkkola/mcp-gateway) · [官网](https://mikkoparkkola.github.io/mcp-gateway/) · 个人维护

**自托管 MCP 网关：为 AI 客户端聚合工具目录并按需调用**

单一 Rust 二进制实现的 MCP 网关与代理，置于 AI 客户端与其工具之间。它将全部 MCP 服务器与 REST API 目录移出暴露的工具列表，客户端只加载固定的少量元工具，通过 gateway_search_tools 搜索、gateway_invoke 调用后端工具。支持从 Claude Desktop、Cursor、Zed 等客户端自动导入配置，内置 110+ 能力、OpenAPI 导入、工具描述投毒校验、可选 mTLS、热重载、熔断与限流，并提供 Web 仪表盘。README 注明基准测试中元路径令牌用量更高，价值在于目录容量与策略路由。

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

- 固定元工具表面（search/invoke）替代全部后端定义，支持大量工具目录
- 内置 110+ 能力，可通过 YAML 或 OpenAPI 导入接入 REST API
- 工具投毒校验、SHA-256 能力固定、可选 mTLS 与消息签名
- 约 8ms 热重载后端与配置，附熔断、重试、限流与健康检查

## 适用场景

- 把多个 MCP 服务器聚合到一个自托管网关后统一管理
- 为接入大量工具的 agent 控制暴露的工具定义数量
- 给 agent 添加自有 REST API 作为可调用工具
- 对后端工具做投毒校验与按用户身份路由

## 场景标签

 · 领域:LLM 基础设施/Agent 工具接入

## 证据(README 行号)

> L20: MCP Gateway is a single Rust binary that sits between an AI client and all of its tools. Connect MCP servers and RE
> L190: MCP Gateway is a tool and capability **router**. It routes MCP tool, resource, and prompt traffic to backend MCP s
> L192: It is not a chat-completions or embeddings proxy. When a backend asks for `sampling/createMessage`, the connected 

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/mcp-gateway 星数(近 11 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 83 --> 95
    line [84, 85, 86, 88, 90, 91, 92, 91, 92, 94, 94]
```

2026-11-12 84 → 2026-12-11 94（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `152cbcd70093` · [字段定义](../../DATASET.md)*
