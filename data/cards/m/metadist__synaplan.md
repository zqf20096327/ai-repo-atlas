# metadist/synaplan

⭐ 1,562 · PHP · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/metadist/synaplan) · [官网](https://www.synaplan.com) · 组织维护

**自托管 AI 知识问答平台：文档问答并经多渠道回复**

自托管的团队 AI 平台：文档接入知识库后以本地或云端模型回答，答案标注来源文件、模型与费用；回复渠道覆盖网站挂件、WhatsApp、Telegram、邮件、Outlook 与 API，邮件/工单经人工审批后发出。支持预置 Agent 模板、MCP 的消费/提供/桥接、agent 在沙箱 sidecar 容器中运行 Python/Node 程序、Jitsi/OpenTalk 实时字幕。Docker Compose 部署，Apache-2.0 许可，提供 Kubernetes Helm charts 与服务器安装脚本。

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

- 本地模型（Ollama）与云端模型按任务并行选配，答案显示费用
- 同一助手经网站挂件、WhatsApp、Telegram、邮件、Outlook、API 回复
- MCP 三种角色：消费外部 MCP 服务器、作为 MCP 服务器、桥接已连接服务
- agent 程序在一次性 sidecar 容器中运行：只读根文件系统、默认无网络、非 root

## 适用场景

- 团队基于自己文档搭建带来源引用的问答助手
- 让 WhatsApp/邮件等渠道的咨询由 AI 回复并人工审批后发出
- 敏感数据不出内网时用本地模型处理，其他走云端模型
- 内网/气隙环境部署多渠道 AI 服务

## 场景标签

`聊天机器人` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L21:  Your documents flow into Synaplan. It answers with a local or a cloud model, shows the source and the cost, waits 
> L90: **Own the stack.** On-prem, EU cloud, Kubernetes, or fully air-gapped. No training on your data, no forced telemetr
> L161: Symfony and Vue, MariaDB VECTOR or Qdrant, Redis, Docker. The core is the app, the database and Redis. Local AI, o

## 星数曲线

```mermaid
xychart-beta
    title "metadist/synaplan 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1188 --> 1852
    line [1243, 1251, 1271, 1311, 1320, 1372, 1429, 1477, 1536, 1596, 1657, 1769, 1797, 1796, 1704, 1797, 1796, 1427, 1437, 1461, 1473, 1483, 1499, 1516, 1529, 1547, 1562]
```

2026-11-26 1,243 → 2026-12-25 1,562（+319）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b6e399765442` · [字段定义](../../DATASET.md)*
