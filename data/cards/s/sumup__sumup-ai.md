# sumup/sumup-ai

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/sumup/sumup-ai) · [官网](https://developer.sumup.com/) · 组织维护

**给 AI agent 接入 SumUp 支付 API 的插件与 MCP**

SumUp 提供的官方集成包，包含 agent skills 和托管 MCP 服务器（mcp.sumup.com），使 AI 编码助手与 agent 客户端能调用 SumUp 账户工具。README 给出 Claude Code、Codex、Cursor、Gemini CLI、Grok Build、Google Antigravity、GitHub Copilot CLI 等多客户端的插件安装步骤，均通过 OAuth 登录 SumUp 账户；另可用 npx skills 独立安装技能，或直接配置 MCP 客户端连接托管服务器。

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

- 托管 MCP 服务器通过 OAuth 连接 SumUp 账户
- 覆盖 Claude Code、Cursor、Gemini CLI 等 8+ 种客户端的插件安装路径
- 可通过 npx skills 独立安装 agent skills

## 适用场景

- 让 Claude Code/Cursor 等 agent 客户端查询和管理 SumUp 商户账户
- 在 AI 工作流中通过 MCP 调用 SumUp 支付功能
- 为支持 Agent Plugins 的客户端安装 SumUp 技能

## 场景标签

 · 领域:支付/开发者工具

## 证据(README 行号)

> L3: Agent skills and hosted MCP for SumUp integrations.
> L57: Both installs bundle SumUp skills and connect to `https://mcp.sumup.com/mcp` through OAuth. To verify the connectio
> L93: Connect your Model Context Protocol (MCP) client to the hosted SumUp server at `https://mcp.sumup.com/mcp` and sign

## 星数曲线

```mermaid
xychart-beta
    title "sumup/sumup-ai 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-10 14 → 2026-12-12 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b55843012836` · [字段定义](../../DATASET.md)*
