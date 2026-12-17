# bailinghub/bailinghub

⭐ 127 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/bailinghub/bailinghub) · [官网](https://www.bailinghub.com) · 组织维护 · 中文 README

**让 Agent 经治理通道操作商城/CRM/ERP 后台的自托管中枢**

BailingHub 是面向已有商城、SaaS、CRM、ERP 的自托管 Agent 业务执行中枢：业务系统通过 OpenAPI/SDK/ACC 契约声明可调用动作，用户经网页聊天、本地智能体或 Dify/n8n/MCP 入口用自然语言触发真实业务操作。中枢负责身份绑定、能力裁剪、风险分级、限流、审批与审计留痕，业务后端保留最终权限裁决。服务端为 Node.js/TypeScript，提供 Docker Demo 与一键安装脚本，不读取业务数据库，也不自动把任意网站变成可操作系统。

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

- 业务系统经 ACC/OpenAPI 声明能力，中枢做白名单、审批与限流治理
- 高风险写操作冻结调用快照并进入审批，批准后仅执行一致请求
- 三类入口共用同一套业务身份、工具范围与审计记录
- 内置订单查询、退款审批、工单与 trace 的确定性 Demo fixture

## 适用场景

- 给商城/SaaS 后台加一个能查订单、办业务的 AI 助手
- 本地 Agent 或 Dify/n8n 复用统一业务身份与审计
- 退款等高风险操作接入审批与留痕流程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **BailingHub（百灵中枢）**是一个面向现有商城、SaaS、CRM、ERP 和内部管理系统的开源 Agent 业务执行中枢。
> L93: ACC（Agent Capability Contract） 是 A2B 场景下的开放能力声明契约，独立规范仓库位于 agent-capability/agent-capability-contract。BailingHub 使用
> L164: BailingHub Core 是独立服务，只通过稳定网络契约与业务系统协作。BailingHub MCP Server 是独立生态适配层；dsh-bailinghub 是 DeepSeek Harness 的独立社区插件。它们

## 星数曲线

```mermaid
xychart-beta
    title "bailinghub/bailinghub 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 126 --> 131
    line [130, 129, 130, 127, 127]
```

2026-11-18 130 → 2026-12-17 127（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0e2be5b36f8b` · [字段定义](../../DATASET.md)*
