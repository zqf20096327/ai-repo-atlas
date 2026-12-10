# lalabase/lalabase

⭐ 173 · Ruby · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/lalabase/lalabase) · [官网](https://lalabase.com) · 组织维护

**给软件机构自托管的项目协作空间，AI 回答引用出处**

面向服务客户项目的软件机构、自由职业者和小型软件公司的自托管协作平台，整合客户/项目组织、任务看板、工时记录、文档、会议转写与摘要等功能。AI 助手基于自身工单、文档、会议等数据回答并附来源引用；AI 默认关闭，启用后可自选提供商或本地端点。通过 Docker Compose 自托管，需至少 2 vCPU、4 GB 内存的服务器，另提供 REST API、MCP server 与 CLI。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 助手跨工单、文档、工时与会议回答并附来源引用
- AI 默认关闭，可自选 OpenAI/Anthropic/Gemini/Mistral 或自建 OpenAI 兼容端点
- MCP server 与 REST API 可接入 Claude、Cursor 或自建 agent
- Docker Compose 一键部署，含 PostgreSQL/pgvector、Valkey、Caddy

## 适用场景

- 软件机构把工单、维基、工时和客户沟通放到一个自托管空间
- 让 AI 回答项目相关问题时给出可核查的来源
- 客户以受控角色参与需求提交和缺陷报告
- 通过 MCP/CLI 让 agent 读写工单和知识库

## 场景标签

`AI 助手` `知识库管理` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5:  A self-hosted project brain for devs and customers.
> L55: - **AI assistant.** One question across tickets, docs, time and meetings, or about the one ticket
> L57: - **Your data, your AI.** The AI stays off until you switch it on. Then you pick the provider:

## 星数曲线

```mermaid
xychart-beta
    title "lalabase/lalabase 星数(近 18 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 137 --> 176
    line [140, 141, 143, 146, 150, 151, 156, 157, 158, 161, 162, 163, 164, 170, 171, 172, 173, 173]
```

2026-11-11 140 → 2026-12-10 173（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9f7b86518b53` · [字段定义](../../DATASET.md)*
