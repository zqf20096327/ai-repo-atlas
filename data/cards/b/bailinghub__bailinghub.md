# bailinghub/bailinghub

⭐ 121 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/bailinghub/bailinghub) · [官网](https://www.bailinghub.com) · 组织维护 · 中文 README

**让 Agent 经治理安全操作现有业务后台的开源中枢**

面向已有商城、SaaS、CRM、ERP 与内部管理系统的自托管 Agent 业务执行中枢：业务系统通过 OpenAPI/SDK/ACC 契约声明可开放的动作，中枢负责身份绑定、能力范围裁剪、白名单、风险分级、限流、审批与全程审计，业务后端仍按原有租户和角色做最终授权。提供网页聊天组件、本地智能体和 API/生态平台三种入口。服务端为 Node.js/TypeScript，需 MySQL 持久化，支持 Docker 与一键脚本部署，目前处于早期公开验证阶段。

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

- A2B（Agent-to-Business）执行治理：能力裁剪、签名、审批、幂等与审计留痕
- 三种入口（网页聊天/本地智能体/Client API）共用同一套业务身份与治理规则
- 高风险写操作先冻结调用快照进入审批，批准后只执行获批的那次请求
- 使用 ACC（Agent Capability Contract）契约模型编译 OpenAPI/SDK 为统一工具定义

## 适用场景

- 让用户通过对话查询订单、创建工单、发起退款等真实业务操作
- 已有 Dify/n8n/MCP 或本地 Agent 的团队复用一套业务身份与审计
- 退款、删除等高风险后台操作纳入审批与追溯流程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **BailingHub（百灵中枢）**是一个面向现有商城、SaaS、CRM、ERP 和内部管理系统的开源 Agent 业务执行中枢。
> L76: 4. **BailingHub 执行治理**：白名单、风险等级、限流、确认、审批和幂等规则在调用前生效。
> L93: ACC（Agent Capability Contract） 是 A2B 场景下的开放能力声明契约，独立规范仓库位于 agent-capability/agent-capability-contract。BailingHub 使用

## 星数曲线

```mermaid
xychart-beta
    title "bailinghub/bailinghub 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 120 --> 131
    line [130, 129, 130, 127, 122, 121, 121]
```

2026-11-27 130 → 2026-12-26 121（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `494c95ebac7d` · [字段定义](../../DATASET.md)*
