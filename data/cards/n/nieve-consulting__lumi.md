# nieve-consulting/lumi

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/nieve-consulting/lumi) · [官网](https://lumi.nieve.ai) · 组织维护

**面向服务型企业的开源 AI 网站接待员：答疑、留资、约会议**

Lumi 是一个部署在企业网站上的 AI 对话组件：从企业自有知识（网站内容、团队、项目、客户、职位）回答访客提问，执行可配置的资格筛选问题，并通过预订页、Google Calendar 或邮件/webhook 完成咨询交接。含可嵌入的 iframe 聊天挂件、管理后台（知识管理、对话审阅、模型用量可见）以及 GraphQL API、流式 agents API 和 MCP 服务器。支持英文与西文本地化。自托管需 Docker Compose 与 OpenAI API key，一个安装对应一家企业；也可使用厂商托管云。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从企业自有知识源回答访客提问并做资格筛选
- 预订/咨询交接支持 Google Calendar、邮件与 webhook
- 提供 GraphQL API、流式 agents API 与 MCP 服务器
- 自托管（Docker Compose）与厂商托管两种运行方式

## 适用场景

- 给咨询公司/代理商网站加一个自动答疑接待机器人
- 自动筛选访客线索并帮客户预约团队会议
- 自托管一个可由团队维护知识和审阅对话的客服系统

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: **An open-source AI website concierge for agencies, consultancies and other service businesses.**
> L9: Lumi answers your website visitors' questions from your business knowledge, asks the questions that tell you whether

## 星数曲线

```mermaid
xychart-beta
    title "nieve-consulting/lumi 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c0c5ff2aeea8` · [字段定义](../../DATASET.md)*
