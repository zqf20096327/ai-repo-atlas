# omnesis-dev/Omnesis

⭐ 75 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**本地优先的个人数据索引与搜索服务，含内置问答 agent**

Omnesis 将邮件、消息、笔记、日历、文件、健康、财务等 40 余类来源同步到自托管机器上的统一索引，支持关键词+语义混合搜索、结构化过滤和 SQL 查询，并通过人物图与引用图关联跨平台数据。内置 agent 可基于数据回答并附引用，也可通过 MCP 接入 Claude、ChatGPT 等外部 agent，按连接审批并限制访问范围。数据留在自有设备，无账号要求；安装器依赖 Node，Windows 部分需从源码手动运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同步 40 余类个人数据源到本地统一索引
- 关键词+语义混合搜索、结构化过滤与 SQL 查询
- 内置 agent 与经 MCP 接入的外部 agent（Answer/Direct/Notes 三级访问）
- 静态加密、scoped token 与隐私审查机制

## 适用场景

- 在一个入口搜索跨平台的邮件、聊天与文档历史
- 让 agent 基于个人数据回答消费、健康、日程等问题
- 自托管环境中管理个人知识库并控制隐私披露

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L15: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L19: On top sits a built-in **agent**, in the web portal and the iOS and Android apps, that answers questions from your 
> L113: **External agents** reach Omnesis through one MCP endpoint, `/mcp`, with OAuth. You approve each connection and ch

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 48 --> 77
    line [50, 51, 52, 53, 55, 59, 63, 65, 66, 69, 70, 71, 73, 75, 75]
```

2026-11-12 50 → 2026-12-11 75（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cd7ef154e2e1` · [字段定义](../../DATASET.md)*
