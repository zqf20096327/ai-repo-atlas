# pubnub/pubnub-mcp-server

⭐ 33 · TypeScript · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/pubnub/pubnub-mcp-server) · [官网](https://www.npmjs.com/package/@pubnub/mcp) · 组织维护

**向 AI 编码工具暴露 PubNub SDK 文档与 API 的 MCP 服务器**

PubNub 官方提供的 Model Context Protocol 服务器，供 Cursor、Claude Desktop、Claude Code、Codex、Gemini CLI、VS Code、OpenCode 等 MCP 客户端接入。托管版（mcp.pubnub.com）经 OAuth 认证免安装；本地版通过 npx 运行、需 Node.js v20+。提供的工具覆盖 20+ 语言的 SDK 文档检索、应用与 keyset 管理、消息收发与订阅、presence 查询、App Context CRUD、用量指标与 Illuminate 分析资源管理。部分功能（如完整分析）需 PubNub Manage Premium；建议配置 Service Integration API key 以解锁更多功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 get_sdk_documentation 等 20+ 语言 SDK 文档与迁移指南工具
- 支持 PubNub 应用/keyset 管理与用量指标查询
- 提供消息收发、订阅、presence 与 App Context CRUD 工具
- 托管版 OAuth 认证免安装，本地版 npx 一行启动

## 适用场景

- 在 AI 编码助手中直接查询 PubNub SDK 文档与最佳实践
- 通过对话创建和管理 PubNub 应用与 keyset
- 让 AI 代理代为收发实时消息和查询频道 presence

## 场景标签

 · 领域:开发者工具/实时通信 API

## 证据(README 行号)

> L3: A hosted Model Context Protocol (MCP) server that exposes PubNub SDK documentation and PubNub API resources to LLM-p
> L17: - **🔧 Multi-Platform Integration** - Works with Cursor, Visual Studio Code, Claude Code, and other MCP-compatible A

## 星数曲线

```mermaid
xychart-beta
    title "pubnub/pubnub-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-10 33 → 2026-12-09 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d76a5f0afbf9` · [字段定义](../../DATASET.md)*
