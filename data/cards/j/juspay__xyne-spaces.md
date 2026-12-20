# juspay/xyne-spaces

⭐ 948 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/juspay/xyne-spaces) · [官网](https://xyne.ai) · 组织维护

**面向企业的组织上下文层与人类/AI 协作平台**

Juspay 开源的组织操作系统：连接器将 Slack、Google Workspace、Microsoft 365、Jira、Confluence 等来源的数据规范化入 PostgreSQL/Vespa，经权限感知 API 服务于人与 agent。围绕上下文提供 8 个组织应用（Call、Claw agent、Agentic Search、Automations、客服工单、Chat、Canvas、Tickets）。agent 运行在三层隔离沙箱中：运行时无密钥、shell 在 Kata QEMU microVM 内且无网络出口、写操作需用户审批。安装需 Node.js 22.x、pnpm 与容器运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接器将多来源数据规范化入 PostgreSQL/Vespa 并附 ACL 索引
- agent 沙箱三层隔离：无密钥运行时、Kata microVM shell、写操作人工审批
- Claw Auth 提供 50+ MCP 集成，工具按用户连接情况作用域化
- pnpm run up 一条命令完成本地环境搭建与多应用 TUI 启动

## 适用场景

- 把组织内散落的对话、文档、工单集中为可检索的上下文库
- 让 agent 在权限约束下搜索、起草、分诊并操作外部系统
- 团队在实时协作应用中与 agent 共同处理工单与文档

## 场景标签

`AI 助手` `知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Real-time, permission-aware and built for agents.
> L51: - **Context** — the store at the center: connectors bring in what the org knows, and
> L73: Agents run inside an isolated sandbox with no credentials of their own, reach your context

## 星数曲线

```mermaid
xychart-beta
    title "juspay/xyne-spaces 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 821 --> 959
    line [832, 833, 835, 836, 835, 836, 837, 838, 840, 839, 840, 875, 948, 948]
```

2026-11-21 832 → 2026-12-20 948（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `615e64d3aaff` · [字段定义](../../DATASET.md)*
