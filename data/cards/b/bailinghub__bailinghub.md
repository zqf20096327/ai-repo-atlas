# bailinghub/bailinghub

⭐ 122 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/bailinghub/bailinghub) · [官网](https://www.bailinghub.com) · 组织维护 · 中文 README

**让 Agent 受治理地对话操作已有业务后台的开源自托管中枢**

面向已有商城、SaaS、CRM、ERP 的 Agent 业务执行中枢：业务系统通过 OpenAPI/SDK/ACC 契约声明可开放的动作，Agent 从网页聊天、本地智能体或 Dify/n8n/MCP 等入口以自然语言触发调用；中枢负责身份绑定、能力裁剪、白名单、风险分级、限流、审批与全程审计 trace，业务系统保留最终权限裁决。不接管业务数据库、不做浏览器 RPA；服务端为 Node.js/TypeScript，需独立 MySQL 持久化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 能力声明契约 ACC：把 OpenAPI/SDK 编译为统一工具定义并治理调用
- 高风险写操作先冻结调用快照进入审批，批准后仅放行一致请求
- 三种入口（网页聊天/本地智能体/Client API）共享同一套能力与审计
- 全程 trace 留痕，Agent Session 可撤销、任务可暂停

## 适用场景

- 给现有商城后台加一个能查订单、办退款审批的对话助手
- 复用已有 MCP/Dify/n8n 入口接入统一的业务身份与审计
- 让本地 Agent 在权限与审批边界内操作 CRM/ERP 数据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **BailingHub（百灵中枢）**是一个面向现有商城、SaaS、CRM、ERP 和内部管理系统的开源 Agent 业务执行中枢。
> L73: 1. **业务系统声明能力**：只开放准备交给 Agent 的查询、创建、修改或申请动作。
> L76: 4. **BailingHub 执行治理**：白名单、风险等级、限流、确认、审批和幂等规则在调用前生效。

## 星数曲线

```mermaid
xychart-beta
    title "bailinghub/bailinghub 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-25", "2027-01-02"]
    y-axis "stars" 120 --> 131
    line [130, 129, 130, 127, 122, 121, 121]
```

2026-12-03 130 → 2027-01-02 121（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3e1273a37abe` · [字段定义](../../DATASET.md)*
