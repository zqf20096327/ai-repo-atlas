# lobu-ai/lobu

⭐ 240 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/lobu-ai/lobu) · [官网](https://lobu.ai) · 组织维护

**给 AI Agent 提供共享工具、记忆与自动化的自托管数据层**

Lobu 以 MCP 服务器的形式为已有 Agent（Claude Code、ChatGPT、Codex、Cursor 等）提供共享上下文：工具连接一次后，事件进入 append-only 日志，索引为可检索的组织记忆与类型化实体（Company/Project/Customer 等），任何被授权的 MCP 客户端按权限读写同一状态。支持创建拥有独立身份、工具与历史记录的持久化专家 Agent，以及定时/事件触发的自动化。本地运行默认内嵌 Postgres 并打开 :8787 Web UI；可自托管或使用 Lobu Cloud。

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

- 任何 MCP 客户端接入共享上下文，无需 Lobu 运行时
- append-only 事件日志 + 类型化实体图谱，按调用者权限检索
- 持久化专家 Agent：独立身份、工具、会话历史与访问策略
- CLI 与 TypeScript SDK 可脱离 Agent 直接操作记忆与实体

## 适用场景

- 让 ChatGPT/Claude 共享同一份公司知识库与项目记忆
- 把客户调研、工单分诊等职责交给持久化专家 Agent
- 自动化读取数据源并在无人在场时通知 Slack 或开工单

## 场景标签

`Agent 记忆` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L94: Instead of every agent rebuilding the same state through per-session tool calls, Lobu runs a shared data layer:
> L98: - **Use from any agent.** Authorized MCP clients read and contribute to the same organizational state according to 
> L48: The same MCP endpoint works with **Claude Code, Codex, OpenCode, Antigravity, ChatGPT, Claude Desktop, Cursor**, an

## 星数曲线

```mermaid
xychart-beta
    title "lobu-ai/lobu 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 239 --> 241
    line [240, 240]
```

2026-12-02 240 → 2026-12-05 240（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `8a5a661fdb95` · [字段定义](../../DATASET.md)*
