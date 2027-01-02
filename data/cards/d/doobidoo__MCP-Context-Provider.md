# doobidoo/MCP-Context-Provider

⭐ 32 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/doobidoo/MCP-Context-Provider) · 个人维护

**给 Claude 提供跨会话持久工具上下文的 MCP 服务器**

TypeScript 编写的 MCP 服务器，向 Claude Desktop 与 Claude Code 注入两类持久化内容：手动编写的 Contexts（静态工具规则，200–1000 tokens）与从会话提炼、带置信度评分的 Instincts（20–80 tokens），候选规则需人工批准后才生效。提供 stdio 与 HTTP 两种传输、CLI（mcp-cp）管理 instinct 生命周期、可选 Memory Bridge 同步至 mcp-memory-service。需要 Node.js 22.12.0+，可通过 .mcpb 安装包、Claude Code 插件市场或源码方式部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Contexts（静态规则）与 Instincts（会话提炼、置信度评分、人工审批后生效）双机制
- 提供 stdio 与 HTTP 传输，HTTP 模式默认绑定 127.0.0.1 并要求 API key 才能对外
- 提供 14 个 MCP 工具与 mcp-cp CLI 管理 instinct 审批、导入与合并
- 可选 Memory Bridge 将 instincts/contexts 同步到 mcp-memory-service

## 适用场景

- 避免每次新对话都重新给 Claude 说明工具使用规则
- 把会话中反复纠正的经验沉淀为可审批的规则
- 在多台机器间同步上下文与本能规则

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: A TypeScript MCP server that gives Claude persistent **Contexts** (static tool rules) and **Instincts** (learned, co
> L23: - **MCP Server** (`src/server/index.ts`) — stdio + HTTP transport

## 星数曲线

```mermaid
xychart-beta
    title "doobidoo/MCP-Context-Provider 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-04 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4b6754a1ff47` · [字段定义](../../DATASET.md)*
