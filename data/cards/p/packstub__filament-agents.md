# packstub/filament-agents

⭐ 15 · PHP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/packstub/filament-agents) · [官网](https://packstub.dev/plugins/filament-agents) · 个人维护

**为 Filament v5 面板提供内嵌 AI 助手与 MCP 服务器**

一个 Filament v5 插件，基于 laravel/ai 与 laravel/mcp，在管理面板内提供聊天助手，同时通过 MCP 端点向 Claude Code、Cursor 等客户端暴露同一份工具列表。工具声明 ability 权限，复用面板登录用户的授权；写操作在聊天中以 Approve/Reject 确认；回答可附带资源自身的表格与图表；提供每用户/每工作区的用量预算、模型故障切换（AGENT_FAILOVER）、多语言界面与多租户支持。依赖 PHP 8.3+、Laravel 13.x、队列进程（或 sync 驱动）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次编写工具，聊天与 MCP 客户端（Claude Code、Cursor）共用
- 沿用面板自身授权，令牌可进一步收窄权限，写操作聊天内审批
- 回答内嵌 Filament 资源表格与柱/折/饼/环图
- 每用户与每工作区的回答/token 预算与运营面板

## 适用场景

- 在 Filament 后台用自然语言查询并生成带行操作的实时表格
- 让 Claude Code / Cursor 通过 MCP 调用面板内同一套业务工具
- 对写操作要求人工在聊天中确认审批的后台流程
- 多租户 SaaS 中按工作区隔离助手与用量限额

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: An in-panel AI assistant and an MCP server for your Filament v5 panel, built on laravel/ai and laravel/mcp. Write a
> L29: - **Your assistant, your prompt**: a scaffolded agent class on Anthropic, OpenAI, Gemini or xAI, with failover.

## 星数曲线

```mermaid
xychart-beta
    title "packstub/filament-agents 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1debefddc194` · [字段定义](../../DATASET.md)*
