# omnesis-dev/Omnesis

⭐ 81 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/omnesis-dev/Omnesis) · [官网](https://omnesis.dev) · 组织维护

**自托管个人数据索引：40+来源统一搜索并供 Agent 查询**

自托管平台，将邮件、消息、笔记、日历、健康、财务等 40+ 数据源同步到自有机器上的单一搜索索引；搜索为关键词与语义混合排序，支持结构化过滤和对数值数据的 SQL 查询。内置 people graph 与 reference graph 做跨平台人物合并与文档关联。内置沙箱化 Agent 可带引用回答问题，也可通过 MCP 接入外部 Agent（Claude、ChatGPT、Codex 等），每个连接由用户审批并限定数据范围，答案可经隐私审查器过滤。安装器支持 macOS 与 Linux，Windows 需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 40+ 数据源同步为本地混合搜索索引（关键词+语义+SQL）
- 人物图合并跨平台身份，引用图链接线程/附件/文档
- 沙箱内置 Agent 带引用回答；外部 Agent 经 MCP/OAuth 受控接入
- 本地优先：数据留在自有机器，静态加密，外发内容逐项可控

## 适用场景

- 用一个问题跨邮件/消息/健康/财务数据做检索与汇总
- 让 Claude 或 ChatGPT 通过 MCP 受控查询个人数据
- 跨平台检索某人的全部对话记录
- 在本地 NAS 上自托管个人知识库与生活日志

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L15: Omnesis syncs your email, messages, notes, calendars, tasks, contacts, files, health data, finances, meetings, phot
> L121: **External agents** reach Omnesis through one MCP endpoint, `/mcp`, with OAuth. You approve each connection and ch

## 星数曲线

```mermaid
xychart-beta
    title "omnesis-dev/Omnesis 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 53 --> 83
    line [55, 59, 63, 65, 66, 69, 70, 71, 73, 75, 76, 78, 79, 80, 81, 81]
```

2026-11-25 55 → 2026-12-24 81（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b97ae3b0778c` · [字段定义](../../DATASET.md)*
