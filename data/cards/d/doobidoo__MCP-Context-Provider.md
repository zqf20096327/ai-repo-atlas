# doobidoo/MCP-Context-Provider

⭐ 32 · TypeScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/doobidoo/MCP-Context-Provider) · 个人维护

**为 Claude 提供跨会话持久上下文与规则的 MCP 服务器**

TypeScript 编写的 MCP 服务器（stdio + HTTP），向 Claude Desktop 与 Claude Code 注入两类内容：手工编写的静态 Context（工具规则、语法偏好、自动修正）与从会话中提炼、带置信度评分的 Instinct。提供 mcp-cp CLI 管理 instinct 审批生命周期，13 个 MCP 工具覆盖读取、合并、审批、同步；可选 Memory Bridge 与 mcp-memory-service 同步实现跨机器迁移。需从源码 npm 构建运行，候选 instinct 须人工批准后生效。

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

- Context（静态规则）与 Instinct（置信度评分的学习规则）双层注入机制
- 13 个 MCP 工具 + mcp-cp CLI 管理 instinct 审批与合并
- /instill 技能从会话中提炼候选规则，须人工批准后激活
- 可选 Memory Bridge 与 mcp-memory-service 跨机器同步

## 适用场景

- 避免每次新对话重新向 Claude 说明工具使用规范
- 把会话中纠正过的错误模式固化为可复用规则
- 多台机器之间同步上下文规则库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: A TypeScript MCP server that gives Claude persistent **Contexts** (static tool rules) and **Instincts** (learned, co
> L23: - **MCP Server** (`src/server/index.ts`) — stdio + HTTP transport

## 星数曲线

```mermaid
xychart-beta
    title "doobidoo/MCP-Context-Provider 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-19", "2026-12-03", "2026-12-10"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-11 30 → 2026-12-10 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `50fb02bdde67` · [字段定义](../../DATASET.md)*
