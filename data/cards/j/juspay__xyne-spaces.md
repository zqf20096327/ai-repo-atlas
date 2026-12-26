# juspay/xyne-spaces

⭐ 947 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/juspay/xyne-spaces) · [官网](https://xyne.ai) · 组织维护

**给企业与 agent 共用的组织上下文协作平台（Org OS）**

Juspay 开源的 Apache 2.0 协作平台：通过连接器把 Slack、Google Workspace、Microsoft 365、Jira、Confluence 等来源的数据规范化入 PostgreSQL/Vespa 索引，形成带权限控制的组织上下文存储，并以 API 供人与 agent 共同读取。围绕该存储提供八个应用：Call、Claw（沙箱 agent）、Agentic Search、Automations、客服工单、Chat、Canvas、Tickets。agent 运行在无密钥的沙箱中，经网关校验权限，写操作需人工批准。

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

- 连接器统一汇聚 Slack/Google Workspace/M365/Jira/Confluence 数据到带 ACL 的上下文存储
- 三层 agent 沙箱架构：运行时不持密钥、shell 在 Kata QEMU microVM 中且断网
- 写操作（代用户发消息/建工单/改画布）需线程内批准卡片确认
- Claw Auth 提供 50+ MCP 集成（GitHub、Notion、BigQuery、Salesforce 等）

## 适用场景

- 把分散在 Slack、邮件、工单里的组织知识汇成一个可搜索的上下文库
- 让有权限继承的 agent 在团队线程中做检索、摘要、草拟与工单分诊
- 用自动化任务做 SLA 跟踪、每日简报与实体抽取
- 为客服团队搭建带队列与分诊的工单台

## 场景标签

`知识库管理` `聊天机器人` `语义搜索` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: Around that core sit the org apps — Call · Claw · Agentic Search ·
> L73: Agents run inside an isolated sandbox with no credentials of their own, reach your context
> L104: **The gateway holds everything.** `claw-auth` verifies the HMAC-signed webhook from Spaces,

## 星数曲线

```mermaid
xychart-beta
    title "juspay/xyne-spaces 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 824 --> 959
    line [835, 836, 835, 836, 837, 838, 840, 839, 840, 875, 948, 947, 947]
```

2026-11-27 835 → 2026-12-26 947（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ea70c965bd9b` · [字段定义](../../DATASET.md)*
