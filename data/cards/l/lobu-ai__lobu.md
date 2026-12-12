# lobu-ai/lobu

⭐ 243 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/lobu-ai/lobu) · [官网](https://lobu.ai) · 组织维护

**给 agent 提供共享工具、记忆与自动化的自托管基础设施**

Lobu 以 MCP 服务器的形式运行：工具、组织记忆与 Automations 存放在 Lobu 侧，ChatGPT、Claude、Codex 等任意 MCP 客户端通过连接读取同一份权限感知的上下文与事件历史。核心机制包括连接器写入的 append-only 事件日志、按实体（公司/项目/客户）索引的 context graph、持久化 specialist agent 与版本化 Automations。可用 CLI 本地运行（内嵌 Postgres）或使用 Lobu Cloud，提供 Mac 应用与 Chrome 扩展，附 TypeScript SDK。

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

- 任意 MCP 客户端（Claude Code/ChatGPT/Cursor 等）共享同一上下文与工具
- 连接器事件日志 + 实体链接的 context graph，按调用者权限检索
- 持久化 specialist agent 与跨 agent 任务委派
- 本地运行内嵌 Postgres，支持外部 Postgres + pgvector 与 Docker 部署

## 适用场景

- 让多个 agent 复用同一份已连接的公司上下文，不必每次会话重建
- 把客户调研、支持分诊等长期职责交给持久化 specialist
- 用自动化在无人在线时读取数据源并触发 Slack 通知或开单

## 场景标签

`Agent 记忆` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Lobu is open source. Your tools, memory and Automations live in Lobu, so ChatGPT, Claude, Slack
> L36: Point any MCP client at Lobu. No Lobu agent runtime or `lobu.config.ts` is required.
> L94: Instead of every agent rebuilding the same state through per-session tool calls, Lobu runs a shared data layer:

## 星数曲线

```mermaid
xychart-beta
    title "lobu-ai/lobu 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 239 --> 244
    line [240, 241, 243, 243]
```

2026-12-02 240 → 2026-12-12 243（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6ff3e22e1931` · [字段定义](../../DATASET.md)*
