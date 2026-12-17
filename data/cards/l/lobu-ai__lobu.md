# lobu-ai/lobu

⭐ 243 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/lobu-ai/lobu) · [官网](https://lobu.ai) · 组织维护

**给 AI agent 提供共享工具、记忆与自动化托管的开源平台**

Lobu 是一个可自托管的 agent 基础设施层：工具、记忆与 Automations 存放在 Lobu 侧，ChatGPT、Claude、Codex 等 MCP 客户端通过统一端点读取和写入同一份带权限控制的上下文。核心机制包括 append-only 事件日志、实体化的 context graph、持久化 specialist（有独立身份/工具/历史）以及服务端的权限与审计。提供 CLI、TypeScript SDK、Mac 应用与 Chrome 扩展；本地运行默认内嵌 Postgres，需 pgvector 支持，也可使用外部数据库或 Lobu Cloud。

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

- 任意 MCP 客户端接入：Claude Code、Codex、ChatGPT、Cursor、Gemini 等（lobu connect 自动检测）
- append-only 事件日志 + 实体化 context graph 构成共享组织记忆
- 持久化 specialist：拥有身份文件、工具、会话历史与访问策略，可被外部 agent 委派
- 提供 CLI、TypeScript SDK、Mac 应用、Chrome 扩展与 Docker 部署

## 适用场景

- 让多个 agent 共享同一份工具连接与组织记忆，无需每次会话重建上下文
- 把客户调研、支持分诊等职责交给持久化 specialist 长期负责
- 个人或公司统一管理工具凭证、权限审批与操作审计
- 定时或事件驱动的后台自动化任务（Automations）

## 场景标签

`Agent 记忆` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Lobu is open source. Your tools, memory and Automations live in Lobu, so ChatGPT, Claude, Slack
> L48: The same MCP endpoint works with **Claude Code, Codex, OpenCode, Antigravity, ChatGPT, Claude Desktop, Gemini, Curs
> L96: Instead of every agent rebuilding the same state through per-session tool calls, Lobu runs a shared data layer:

## 星数曲线

```mermaid
xychart-beta
    title "lobu-ai/lobu 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-10", "2026-12-17"]
    y-axis "stars" 239 --> 244
    line [240, 241, 243, 243]
```

2026-12-02 240 → 2026-12-17 243（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a4435e282688` · [字段定义](../../DATASET.md)*
