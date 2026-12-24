# metadist/synaplan

⭐ 1,547 · PHP · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/metadist/synaplan) · [官网](https://www.synaplan.com) · 组织维护

**自托管 AI 平台：基于自有知识库和多渠道回答**

自托管的开源平台，将用户文档接入 AI 问答：本地模型（Ollama）与云模型按任务搭配，每条回答显示来源文件、模型、token 与费用，邮件/工单发出前需人工批准。可通过网页、WhatsApp、Telegram、email、Outlook、网站组件及 API 接入提问；文件保留在 Nextcloud/OpenCloud/Dropbox。支持 MCP 消费/提供/桥接、agent 在沙箱 sidecar 容器中运行短程序、Jitsi/OpenTalk 实时字幕。Docker Compose 部署需 8 GB 内存，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地与云模型并存，敏感内容走本地 Ollama，回答标注模型与费用
- 多渠道接入：网站组件、WhatsApp、Telegram、email、Outlook、API
- MCP 三重角色：消费 MCP 服务器、对外提供 MCP server、桥接已连接服务
- agent 程序在只读根文件系统、默认无网络的 sidecar 容器中运行

## 适用场景

- 让团队基于自有文档（手册、文章、知识库）构建问答助手
- 在 WhatsApp/邮件等渠道接入同一个 AI 助手，敏感工作留在本地模型
- 连接 MCP 工具（wiki、工单系统、网盘）并通过统一入口调用
- 给 Jitsi/OpenTalk 会议生成实时字幕与会议纪要

## 场景标签

`聊天机器人` `RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21:  Your documents flow into Synaplan. It answers with a local or a cloud model, shows the source and the cost, waits 
> L159: Symfony and Vue, MariaDB VECTOR or Qdrant, Redis, Docker. The core is the app, the database and Redis. Local AI, o

## 星数曲线

```mermaid
xychart-beta
    title "metadist/synaplan 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1126 --> 1858
    line [1187, 1243, 1251, 1271, 1311, 1320, 1372, 1429, 1477, 1536, 1596, 1657, 1769, 1797, 1796, 1704, 1797, 1796, 1427, 1437, 1461, 1473, 1483, 1499, 1516, 1529, 1547]
```

2026-11-25 1,187 → 2026-12-24 1,547（+360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `69cfe6993a0e` · [字段定义](../../DATASET.md)*
