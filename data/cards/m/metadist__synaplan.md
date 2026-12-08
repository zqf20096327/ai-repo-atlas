# metadist/synaplan

⭐ 1,769 · PHP · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/metadist/synaplan) · [官网](https://www.synaplan.com) · 组织维护

**自托管 AI 助手平台：知识库+多模型+多渠道接入**

开源自托管平台，在同一助手上打通网站聊天窗口、WhatsApp、邮件、Outlook 与 Nextcloud/OpenCloud 等文件渠道；文档进入知识文件夹后通过 RAG 供对话检索，每条回答标注所用模型与费用。本地模型（Ollama）与云端模型（OpenAI/Anthropic 等）可混用，planner 控制高成本模型的调用范围，外发邮件/工单需人工审批。基于 Symfony、Vue、MariaDB VECTOR/Qdrant、Redis，通过 Docker Compose 部署；提供 MCP 的消费、服务端与桥接三种模式，代码执行在带沙箱限制的 sidecar 容器内完成。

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

- 多渠道同一助手：网页、WhatsApp、邮件、Outlook 插件与网站聊天组件
- 本地与云模型混用，每条回答显示模型与价格
- 消费/提供/桥接三种 MCP 模式，兼容 /v1/messages 端点
- 沙箱 sidecar 运行 Python/Node 程序，只读根文件系统、默认无网络

## 适用场景

- 在企业自建服务器上搭建基于自有文档的问答助手
- 用同一个 AI 助手同时回复网站、WhatsApp 与邮件渠道的咨询
- 数据敏感场景用本地模型处理，其余走云端模型并统计成本
- 为 Jitsi/OpenTalk 会议生成实时字幕与纪要

## 场景标签

`AI 助手` `聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: Build agents on your own documents and put them wherever work happens: the web, WhatsApp, email, Outlook, and the fi
> L25: The same assistant answers on your website, in WhatsApp, by email, in Outlook, and on the files in OpenCloud, Nextc
> L128: Symfony and Vue, MariaDB VECTOR or Qdrant, Redis, Docker. The core is the app, the database and Redis. Local AI, o

## 星数曲线

```mermaid
xychart-beta
    title "metadist/synaplan 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 640 --> 1749
    line [732, 817, 853, 893, 856, 919, 945, 974, 1024, 1027, 966, 1015, 1044, 1107, 1187, 1243, 1251, 1271, 1311, 1320, 1372, 1429, 1477, 1536, 1596, 1657, 1657]
```

2026-11-08 732 → 2026-12-08 1,657（+925）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9bdbed817f21` · [字段定义](../../DATASET.md)*
