# emqx/mcp-typescript-sdk

⭐ 96 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/emqx/mcp-typescript-sdk) · 组织维护

**为浏览器与 Node.js 开发者提供基于 MQTT 传输的 MCP 协议 TypeScript SDK**

以 MQTT 作为 Model Context Protocol 传输层的 TypeScript SDK，提供 McpMqttServer 与 McpMqttClient 两类接口：服务端注册 tool/resource、管理生命周期，客户端通过 MQTT 主题自动发现服务、列举并调用工具、读取资源与流式数据。遵循 MCP 规范 v2024-11-05 与 JSON-RPC 2.0 错误码，用 Zod 做参数校验，自动检测浏览器（WebSocket）与 Node.js（TCP）环境。要求 Node.js >= 18，另提供 Python/Erlang/C 等其他语言实现入口。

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

- 以 MQTT 为传输层实现 MCP，浏览器与 Node.js 双环境自动检测
- 遵循 MCP 规范 v2024-11-05，完整支持 tools 与 resources
- 基于 MQTT 主题的服务端自动发现机制
- Zod schema 校验与资源流式传输

## 适用场景

- 在浏览器页面中通过 WebSocket 与 MCP 服务端通信控制音视频等能力
- 用 MQTT broker 连接多个 MCP 客户端与服务端实现服务发现
- 为嵌入式/受限网络场景搭建跨端 MCP 通信

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A TypeScript SDK for implementing Model Context Protocol (MCP) over MQTT, supporting both browser and Node.js enviro
> L20: - 🌐 **MQTT Transport**: Uses MQTT as the transport layer for reliable MCP communication
> L22: - 📋 **Standards Compliant**: Follows MCP specification v2024-11-05

## 星数曲线

```mermaid
xychart-beta
    title "emqx/mcp-typescript-sdk 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 95 --> 98
    line [97, 96, 96]
```

2026-12-03 97 → 2027-01-01 96（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `eebbe8f00c32` · [字段定义](../../DATASET.md)*
