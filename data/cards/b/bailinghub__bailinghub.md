# bailinghub/bailinghub

⭐ 122 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/bailinghub/bailinghub) · [官网](https://www.bailinghub.com) · 组织维护 · 中文 README

**自托管 Agent 业务执行中枢：让 Agent 安全操作现有后台**

面向已有商城、SaaS、CRM、ERP 的开源 Agent 业务执行中枢：业务系统声明可开放接口，Agent 从网页聊天窗、本地智能体或 Dify/n8n/MCP 入口用自然语言调用。中枢负责身份绑定、能力范围裁剪、白名单、风险分级、审批冻结、限流与审计 trace；业务系统保留最终权限裁决。服务端 Node.js/TypeScript，控制台 Vue，需 MySQL 持久化，Apache 2.0。要求业务提供可调用接口，不做浏览器 RPA。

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

- A2B 场景治理：能力声明、风险分级、审批冻结、幂等与限流
- 三种入口（聊天组件/本地智能体/Client API）共享同一套业务配置与审计
- ACC 契约把 OpenAPI/SDK 编译为统一工具定义（x-agent-capability）
- 高风险写操作先冻结调用快照，批准后只执行获批请求

## 适用场景

- 给现有商城后台加一个能查订单、发退款审批的 AI 助手
- 让本地 Agent 通过授权操作 CRM/ERP 且保留原有权限与审计
- 统一管理多个 Agent 入口的工具范围与执行留痕
- 退款、删除等高风险操作走审批流后执行

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **BailingHub（百灵中枢）**是一个面向现有商城、SaaS、CRM、ERP 和内部管理系统的开源 Agent 业务执行中枢。
> L7: 把“查订单、改资料、创建工单、发起审批”等你主动开放的后台能力接进来，用户就能从网页聊天窗、本地智能体或 Dify / n8n / MCP 等入口，用自然语言完成真实业务操作。BailingHub 负责身份绑定、能力范围、风险控制和
> L76: 4. **BailingHub 执行治理**：白名单、风险等级、限流、确认、审批和幂等规则在调用前生效。

## 星数曲线

```mermaid
xychart-beta
    title "bailinghub/bailinghub 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 121 --> 131
    line [130, 129, 130, 127, 122, 122]
```

2026-11-24 130 → 2026-12-23 122（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `63428bc8707f` · [字段定义](../../DATASET.md)*
