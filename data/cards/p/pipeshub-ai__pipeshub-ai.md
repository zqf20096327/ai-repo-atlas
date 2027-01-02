# pipeshub-ai/pipeshub-ai

⭐ 4,235 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/pipeshub-ai/pipeshub-ai) · [官网](https://pipeshub.com) · 组织维护

**给企业与 AI agent 提供跨 50+ 系统的权限感知搜索与引用回答**

开源企业搜索与上下文平台：通过 50+ 连接器接入 Slack、Google Drive、Jira、Confluence、GitHub、Microsoft 365 等系统，连接器同步源数据及其权限；索引管道解析、分块、嵌入并构建知识图谱。回答由 agent 循环生成，结合混合检索、grep 匹配、图谱导航与全文阅读，每次工具调用按请求者权限过滤，回答带块级引用。提供 MCP、Node/Python/Go SDK 与内置 agent，可自托管或用官方云服务；另含 Business/Enterprise 付费版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 企业系统连接器，实时与定时索引
- 每次工具调用按用户权限过滤，回答带块级引用
- 混合检索 + 知识图谱导航 + grep 的 agent 循环
- 提供 MCP、Node.js/Python/Go SDK，支持自托管

## 适用场景

- 企业内部跨 Slack、Drive、Jira 等系统的统一权限搜索
- 让 Claude Code/Cursor 等编程助手接入公司知识库
- 自托管企业 RAG 问答并保留数据在自己的存储中
- 无代码构建企业 agent 并执行跨工具操作

## 场景标签

`RAG` `语义搜索` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3:  An open-source context layer for AI agents and an enterprise search platform
> L41:  PipesHub is an open-source platform for connecting AI applications to the knowledge stored across your company's b
> L66: Questions are answered by an **agent loop**, not a single retrieve-then-generate pass. The agent plans, calls tools

## 星数曲线

```mermaid
xychart-beta
    title "pipeshub-ai/pipeshub-ai 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4172 --> 4241
    line [4177, 4182, 4185, 4187, 4189, 4191, 4196, 4199, 4205, 4208, 4209, 4213, 4214, 4215, 4217, 4221, 4222, 4224, 4226, 4227, 4228, 4236, 4235, 4235]
```

2026-12-03 4,177 → 2027-01-02 4,235（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `39d84c147d23` · [字段定义](../../DATASET.md)*
