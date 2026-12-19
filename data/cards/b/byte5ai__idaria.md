# byte5ai/idaria

⭐ 36 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/byte5ai/idaria) · [官网](https://idaria.ai) · 组织维护

**自托管的 multi-agent 编排运行时：企业团队运行与审计 AI agents**

由 byte5 GmbH 维护的 TypeScript 项目，以 Docker Compose 运行三个容器（Postgres、middleware、admin UI），提供渠道接入（web chat、Teams、Slack、Telegram、Discord、WhatsApp）、orchestrator 分发的 agent 团队、Conductor 确定性工作流、no-code agent Builder 与插件中心（30 个插件）。内置 Privacy Shield（数据源原始结果留在服务器，模型只接收脱敏摘要）、答案核验与哈希链 receipts。MIT 许可，处于 public preview，API 与数据库 schema 在 1.0.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条 docker compose up 部署：自有 Postgres、自有 LLM key、自有基础设施
- Privacy Shield 在服务器保留数据源原始结果，向模型传递脱敏摘要
- Conductor 工作流链式编排 agent/action/人工步骤，含持久审批与崩溃恢复
- 30 个插件连接 Microsoft 365、Google Workspace、Odoo、GitHub 等

## 适用场景

- 团队在自有服务器上运行多 agent 协作并留痕审计
- 欧盟/数据合规场景下用自有 LLM key 处理客户数据
- 用 no-code Builder 描述并生成 agent，打包为 ZIP 安装

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: **idaria is a self-hostable, multiplayer agentic OS that makes AI dependable
> L70: Channels hand each turn to the orchestrator, which routes it to specialist
> L73: pass the Privacy Shield on their way to your LLM provider. The

## 星数曲线

```mermaid
xychart-beta
    title "byte5ai/idaria 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 33, 36, 36]
```

2026-11-30 32 → 2026-12-19 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f2bc0e87bbe4` · [字段定义](../../DATASET.md)*
