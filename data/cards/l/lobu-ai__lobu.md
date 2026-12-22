# lobu-ai/lobu

⭐ 244 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/lobu-ai/lobu) · [官网](https://lobu.ai) · 组织维护

**企业数据的共享上下文层：为 agent 提供记忆与本体**

Lobu 是一个开源的共享数据层：连接器把 Slack、GitHub、CRM、设备与 API 事件写入 append-only 事件日志，索引为可搜索的组织记忆并关联到类型化实体（公司/项目/客户等），形成权限感知的上下文图。任意 MCP 客户端（Claude Code、ChatGPT、Codex、Cursor 等）可读写同一上下文，也可委托给拥有独立身份与策略的持久化 Lobu specialist。提供 CLI、TypeScript SDK、本地栈（内嵌 Postgres + pgvector）与 Docker 部署；身份、权限、审批与审计保持在服务端。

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

- 连接器汇聚事件到 append-only 日志并建立类型化实体图谱
- 任意 MCP 客户端共享同一权限感知的组织记忆
- 持久化 specialist：独立身份、工具、会话历史与访问策略
- 提供 CLI（init/run/connect/memory）、TypeScript SDK 与 REST 工具路由

## 适用场景

- 让多个 agent 复用同一份公司共享上下文而不必每会话重建
- 把客户调研、支持分诊等职责交给持久化 specialist 承接
- 用 SDK/CLI 在无 agent 场景下查询实体与记忆

## 场景标签

`Agent 记忆` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Lobu: the work stays, your agents can change
> L91: Instead of every agent rebuilding the same state through per-session tool calls, Lobu runs a shared data layer:
> L95: - **Use from any agent.** Authorized MCP clients read and contribute to the same organizational state according to 

## 星数曲线

```mermaid
xychart-beta
    title "lobu-ai/lobu 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 239 --> 245
    line [240, 241, 243, 244, 244]
```

2026-12-02 240 → 2026-12-22 244（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3a950c2431e1` · [字段定义](../../DATASET.md)*
