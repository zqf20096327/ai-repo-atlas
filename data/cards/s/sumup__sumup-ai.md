# sumup/sumup-ai

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sumup/sumup-ai) · [官网](https://developer.sumup.com/) · 组织维护

**让 AI 助手接入 SumUp 支付 API 的技能包与托管 MCP 服务**

SumUp 官方发布的 AI 集成资源包：提供 agent skills 与两个托管 MCP 连接（文档查询与 OAuth 登录后的账户工具调用）。README 给出 Claude Code、Codex、Cursor、Gemini CLI、Grok Build、Google Antigravity、GitHub Copilot CLI 等客户端的插件安装命令，也可用 npx skills 单独安装技能。账户工具需 SumUp 登录；docs 连接无需登录。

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

- 两个托管 MCP 连接：sumup-docs（免登录读文档/OpenAPI schema）与 sumup（OAuth 后调用 SumUp API）
- 覆盖 Claude Code、Codex、Cursor、Gemini CLI、Grok Build、Antigravity、Copilot CLI 等客户端的插件安装方式
- npx skills add 命令可单独安装集成指导技能

## 适用场景

- 让编码助手查阅 SumUp 开发者文档与 API schema
- 登录后让助手代为调用 SumUp 账户工具
- 为团队客户端统一导入 SumUp 插件市场

## 场景标签

 · 领域:支付/开发者集成

## 证据(README 行号)

> L3: Agent skills and hosted MCP for SumUp integrations.
> L95: The SumUp plugin configures two Model Context Protocol (MCP) connections over Streamable HTTP.
> L97: - **`sumup-docs`** at `https://mcp.sumup.com/docs/mcp` lets your assistant search and read public developer documen

## 星数曲线

```mermaid
xychart-beta
    title "sumup/sumup-ai 星数(近 2 点)"
    x-axis ["2026-12-10", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-10 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e2e0f7a769b2` · [字段定义](../../DATASET.md)*
