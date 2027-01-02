# lobu-ai/lobu

⭐ 257 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lobu-ai/lobu) · [官网](https://lobu.ai) · 组织维护

**为 AI agent 提供共享上下文层与本体定义的基础设施**

面向企业团队的开源上下文层与本体引擎：通过连接器接入 OAuth 应用、SQL/REST API、webhook 等数据源，写入 append-only 事件日志；在 lobu.config.ts 中一次性声明实体、关系、事件、分段与指标，经 MCP 端点或 TypeScript SDK 供多个 agent 以相同口径读写。附带权限感知的治理策略（Auto/Check/Ask/Block）、审批机制、可断点续跑的 Automations、以及 Slack/Telegram 等多渠道入口。引擎为 Apache-2.0，可本地内嵌运行或经 Postgres/Docker/Kubernetes 自托管；Mac 与 Chrome 伴侣应用不开源。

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

- 一次声明本体，多个授权 agent 经 MCP 读取一致的公司上下文
- append-only 事件日志保留来源、时间与修正历史
- 按工作区/应用/agent 配置 Auto、Check、Ask、Block 治理策略，凭证留在网关侧
- 崩溃可恢复的 Automations 与 React 工作区视图

## 适用场景

- 让多个 AI agent 共享同一份公司实体与指标定义
- 为企业 agent 接入 Jira/Slack 等工具并统一权限与审计
- 将可恢复的后台自动化工作流接入已有 agent（Claude Code/Codex 等）

## 场景标签

`Agent 记忆` `知识图谱` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source context layer and ontology for AI agents.** Connect your company's tools and data, define entities, re
> L101: - **Agent frameworks** help you run an agent loop. Lobu does not replace your loop: keep Claude Code, ChatGPT, Cod
> L132: The Apache-2.0 engine includes the gateway, connector SDK, MCP endpoint, Automations, and event storage. Use the e

## 星数曲线

```mermaid
xychart-beta
    title "lobu-ai/lobu 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 239 --> 258
    line [240, 241, 243, 244, 245, 247, 248, 249, 254, 256, 257, 257]
```

2026-12-04 240 → 2027-01-02 257（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3c5e806769b8` · [字段定义](../../DATASET.md)*
