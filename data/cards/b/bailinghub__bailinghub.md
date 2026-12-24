# bailinghub/bailinghub

⭐ 121 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/bailinghub/bailinghub) · [官网](https://www.bailinghub.com) · 组织维护 · 中文 README

**让 Agent 经治理通道安全操作企业业务后台的中枢**

面向已有商城、SaaS、CRM、ERP 的自托管 Agent 业务执行中枢：业务系统通过 OpenAPI 扩展字段或 SDK 声明可开放的工具，Agent 从网页聊天窗、本地智能体或 Dify/n8n/MCP 入口用自然语言发起操作；中枢负责身份绑定、能力裁剪、风险分级、审批、限流与审计留痕，业务系统仍按原有权限做最终授权。写操作先冻结调用快照进入审批。不读取业务数据库、不模拟点击网页，需业务系统提供可调用接口。服务端 Node.js/TypeScript，控制台 Vue，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 能力声明契约 ACC：把 OpenAPI/SDK 编译成统一工具定义并执行治理
- 高风险写操作先冻结调用快照、进入审批后仅放行获批的那次调用
- 对话、任务、审批、trace 写入中枢独立状态库，Agent Session 可撤销
- 三种入口（嵌入聊天窗/本地智能体/API 与生态平台）共用同一套治理规则

## 适用场景

- 给现有商城或 SaaS 后台增加能查订单、办业务的对话助手
- CRM/ERP 中让 Agent 在审批流程内代员工执行改资料等操作
- 退款、删除等高风险动作需要人工审批与全程留痕的场景

## 场景标签

`工作流自动化` `AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **BailingHub（百灵中枢）**是一个面向现有商城、SaaS、CRM、ERP 和内部管理系统的开源 Agent 业务执行中枢。
> L7: 把“查订单、改资料、创建工单、发起审批”等你主动开放的后台能力接进来，用户就能从网页聊天窗、本地智能体或 Dify / n8n / MCP 等入口，用自然语言完成真实业务操作。BailingHub 负责身份绑定、能力范围、风险控制和

## 星数曲线

```mermaid
xychart-beta
    title "bailinghub/bailinghub 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 121 --> 131
    line [130, 129, 130, 127, 122, 122]
```

2026-11-25 130 → 2026-12-24 122（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `97de8d67981b` · [字段定义](../../DATASET.md)*
