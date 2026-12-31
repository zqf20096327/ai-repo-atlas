# metadist/synaplan

⭐ 1,792 · PHP · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/metadist/synaplan) · [官网](https://www.synaplan.com) · 组织维护

**自托管 AI 知识平台：本地/云模型接自有文档与多渠道**

自托管的开源 AI 平台，将自有文档接入本地或云端模型，在网页、WhatsApp、Telegram、邮件、Outlook 与网站组件等渠道作答，回答标注来源、模型与费用，邮件和工单可设人工审批后发出。支持按任务选模型（本地 Ollama 处理敏感内容）、RAG 知识文件夹、文件云内驻留（Nextcloud/OpenCloud/Dropbox）、MCP 消费/提供/桥接、agent 在一次性安全容器 sidecar 中运行短程序、Jitsi/OpenTalk 实时字幕。Docker Compose 部署需 8 GB 内存，另提供 Helm 图表与 Linux 安装脚本，Apache-2.0 许可，可配 Stripe 按用量计费。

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

- 本地与云模型并存，按任务分配模型并显示每条回答的费用
- 多渠道应答：网站组件、WhatsApp、Telegram、邮件、Outlook、API
- MCP 三合一：消费外部 server、作为 MCP server 提供知识、桥接聚合
- agent 代码在只读、默认无网络的一次性容器 sidecar 中运行

## 适用场景

- 让团队基于自有文档在网站和 WhatsApp/邮件上回答客户问题
- 敏感内容用本地 Ollama 模型处理，不出内网
- 将多个 MCP 服务器桥接为一个入口统一调用
- 为 Jitsi/OpenTalk 会议生成实时字幕与会记

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L21:  Your documents flow into Synaplan. It answers with a local or a cloud model, shows the source and the cost, waits 
> L114: ||Synaplan|Open WebUI|LibreChat|Dify|

## 星数曲线

```mermaid
xychart-beta
    title "metadist/synaplan 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1330 --> 1839
    line [1372, 1429, 1477, 1536, 1596, 1657, 1769, 1797, 1796, 1704, 1797, 1796, 1427, 1437, 1461, 1473, 1483, 1499, 1516, 1529, 1547, 1562, 1582, 1613, 1633, 1720, 1792]
```

2026-12-02 1,372 → 2026-12-31 1,792（+420）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f7bf479de39a` · [字段定义](../../DATASET.md)*
