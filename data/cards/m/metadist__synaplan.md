# metadist/synaplan

⭐ 1,516 · PHP · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/metadist/synaplan) · [官网](https://www.synaplan.com) · 组织维护

**自托管 AI 助手平台：接知识、模型与多渠道对话**

开源自托管的 AI 助手平台：在自有文档上构建 agent，通过网页、WhatsApp、邮件、Outlook 及 Nextcloud/OpenCloud 等文件渠道应答。本地模型与云模型可混合使用，每条回答展示所用模型与价格，planner 只在需要处调用昂贵模型，敏感工作留在 Ollama。技术栈为 Symfony/Vue、MariaDB VECTOR 或 Qdrant、Redis；消费并提供 MCP 服务，计算 sidecar 在沙箱容器中运行 Python/Node 程序。自托管免费（Apache-2.0），托管版需付费或邀请码。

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

- 同一助手覆盖网页、WhatsApp、邮件、Outlook 等渠道，含网站聊天挂件
- 本地与云模型并用，回答展示模型与成本，人工审批后才发邮件/工单
- 消费、提供并桥接 MCP：POST /mcp 服务端 + 连接外部 MCP 服务器
- 沙箱 sidecar 按需运行 Python/Node 程序，只读根文件系统、默认无网络

## 适用场景

- 在自有服务器上搭建接企业知识库（RAG）的客服/内部助手
- 通过 WhatsApp 和邮件自动回复客户咨询并人工把关外发
- 在 Nextcloud 文件上做摘要、翻译与问答，文件留在原云盘
- 用 MCP hub 把多个已有 MCP 服务聚合到一个入口调用

## 场景标签

`AI 助手` `聊天机器人` `RAG` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L5: Build agents on your own documents and put them wherever work happens: the web, WhatsApp, email, Outlook, and the fi
> L131: Symfony and Vue, MariaDB VECTOR or Qdrant, Redis, Docker. The core is the app, the database and Redis. Local AI, o

## 星数曲线

```mermaid
xychart-beta
    title "metadist/synaplan 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1038 --> 1866
    line [1107, 1187, 1243, 1251, 1271, 1311, 1320, 1372, 1429, 1477, 1536, 1596, 1657, 1769, 1797, 1796, 1704, 1797, 1796, 1427, 1437, 1461, 1473, 1483, 1499, 1516]
```

2026-11-23 1,107 → 2026-12-22 1,516（+409）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d844b078cc69` · [字段定义](../../DATASET.md)*
