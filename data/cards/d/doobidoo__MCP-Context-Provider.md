# doobidoo/MCP-Context-Provider

⭐ 32 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/doobidoo/MCP-Context-Provider) · 个人维护

**为 Claude 提供跨会话持久化工具上下文与习得规则的 MCP 服务器**

TypeScript 编写的 MCP 服务器，为 Claude Desktop 与 Claude Code 提供两类持久化内容：人工编写的 Context（静态工具规则，按 glob 匹配工具类别注入）与从会话中蒸馏出的 Instinct（带置信度评分，须经人工批准后生效）。提供 stdio 与 HTTP 两种传输、13 个 MCP 工具、mcp-cp CLI 管理生命周期，并可通过 Memory Bridge 同步到 mcp-memory-service 跨机器使用。支持 .mcpb 包与插件市场安装，存储路径解析不依赖启动目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Context 与 Instinct 双机制：静态规则与带置信度的习得规则分离管理
- Instinct 须人工批准才注入，CLI 提供 approve/reject/import 生命周期管理
- 支持 stdio 与 HTTP 传输，HTTP 默认仅绑定本机并要求 Bearer key
- 可选 Memory Bridge 与 mcp-memory-service 同步，支持跨机器迁移

## 适用场景

- 避免每次新对话都重新向 Claude 交代工具使用规则
- 把多个会话中总结出的经验规则沉淀为可复用配置
- 在多台机器间同步同一套工具上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: A TypeScript MCP server that gives Claude persistent **Contexts** (static tool rules) and **Instincts** (learned, co
> L23: - **MCP Server** (`src/server/index.ts`) — stdio + HTTP transport

## 星数曲线

```mermaid
xychart-beta
    title "doobidoo/MCP-Context-Provider 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-30"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-01 31 → 2026-12-30 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a81d16a88b2e` · [字段定义](../../DATASET.md)*
