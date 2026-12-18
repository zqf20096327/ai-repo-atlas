# lobu-ai/lobu

⭐ 243 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/lobu-ai/lobu) · [官网](https://lobu.ai) · 组织维护

**给企业与个人 agent 提供共享记忆与受管数据层的开源平台**

Lobu 运行一个共享数据层：通过连接器、webhook、API 与设备信号将数据写入 append-only 事件日志，索引为可搜索的组织记忆并关联到类型化实体（公司/项目/客户/事件）。任意 MCP 客户端（Claude Code、Codex、ChatGPT、Cursor、Gemini 等）按权限读取与写入同一上下文，并可把职责委派给持久的 Lobu specialist。提供 Mac 桌面版、Chrome 扩展、Lobu Cloud 或自托管；本地运行内嵌 Postgres，需 ENCRYPTION_KEY 加密凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接器写入 append-only 事件日志并关联类型化实体，构建上下文图
- 任意 MCP 客户端可接入同一权限感知的共享上下文（npx @lobu/cli connect）
- 持久 specialist：独立身份、指令、工具、会话与访问策略，可被其他 agent 经 MCP 调用
- Automations：按调度/连接器事件/手动激活的后台职责，结果持久化并可通知 Slack

## 适用场景

- 让 ChatGPT/Claude 等多个 agent 共享同一份公司上下文而不重复配置
- 把客户调研、支持分诊等职责交给一个持久 specialist 持续跟进
- 自托管治理公司数据接入、权限、审批与审计

## 场景标签

`Agent 记忆` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L89: Instead of every agent rebuilding the same state through per-session tool calls, Lobu runs a shared data layer:
> L93: - **Use from any agent.** Authorized MCP clients read and contribute to the same organizational state according to 
> L50: The same MCP endpoint works with **Claude Code, Codex, OpenCode, Antigravity, ChatGPT, Claude Desktop, Gemini, Curs

## 星数曲线

```mermaid
xychart-beta
    title "lobu-ai/lobu 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-10", "2026-12-18"]
    y-axis "stars" 239 --> 244
    line [240, 241, 243, 243]
```

2026-12-02 240 → 2026-12-18 243（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e5a2488d72da` · [字段定义](../../DATASET.md)*
