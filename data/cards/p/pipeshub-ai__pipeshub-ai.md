# pipeshub-ai/pipeshub-ai

⭐ 4,228 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/pipeshub-ai/pipeshub-ai) · [官网](https://pipeshub.com) · 组织维护

**企业知识上下文层：为人和 AI agent 提供带权限的检索与引用回答**

PipesHub 是开源的企业上下文层与搜索平台：通过 50+ 连接器同步 Slack、Google Drive、Jira、GitHub、Microsoft 365 等系统及其权限，构建统一索引与知识图谱；问答由 agent 循环驱动，结合混合检索、grep、图谱导航与全文阅读，每个工具调用按请求者权限过滤，回答附带块级引用。提供 MCP、Node/Python/Go SDK 供编码代理与应用接入，支持 Docker 自托管或 PipesHub Cloud。社区版之外另有 Business 与 Enterprise 付费版。默认开启使用遥测，可用环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 企业系统连接器，同步权限与实时/定时索引
- agent 循环回答：混合检索、grep、知识图谱导航、全文阅读
- 块级引用回答，并移除编造引用；每次工具调用按用户权限过滤
- 提供 MCP、Node.js/Python/Go SDK 与无代码 agent 构建

## 适用场景

- 让 Claude Code、Cursor 等编码代理检索公司内部 Jira、Slack、GitHub 知识
- 企业内部跨 Slack/Drive/Jira/GitHub 的带权限搜索与引用问答
- 自托管部署企业 AI 搜索并构建自动化 agent 与报表

## 场景标签

`RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3:  An open-source context layer for AI agents and an enterprise search platform
> L43: Connect Slack, Google Drive, GitHub, Microsoft 365, Notion and 50+ other systems. Search across them and get answer
> L138: - 🛠️ **Developer-First and Extensible:** APIs, SDKs, MCP tools, custom connectors, and independently scalable serv

## 星数曲线

```mermaid
xychart-beta
    title "pipeshub-ai/pipeshub-ai 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4164 --> 4233
    line [4169, 4173, 4177, 4182, 4185, 4187, 4189, 4191, 4196, 4199, 4205, 4208, 4209, 4213, 4214, 4215, 4217, 4221, 4222, 4224, 4226, 4227, 4228, 4228]
```

2026-11-30 4,169 → 2026-12-29 4,228（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a49be399737a` · [字段定义](../../DATASET.md)*
