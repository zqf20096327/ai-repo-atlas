# pipeshub-ai/pipeshub-ai

⭐ 4,196 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/pipeshub-ai/pipeshub-ai) · [官网](https://pipeshub.com) · 组织维护

**面向企业与 agent 的开源企业搜索与上下文层：跨 50+ 数据源检索并带引用**

PipesHub 连接 Slack、Google Drive、Jira、GitHub、Microsoft 365 等 50+ 企业系统，同步数据及其权限后建立索引并构建知识图谱，形成统一上下文层。检索采用混合搜索、模式匹配、知识图谱导航与文档阅读的 agent 循环，每次工具调用按请求用户权限过滤，答案带块级引用。可通过 MCP、Python/Node.js/Go SDK 供自有 agent 调用，也可自建 no-code agent。部署用 Docker Compose 交互式安装脚本或源码构建；社区版开源，Business/Enterprise 付费版提供权限同步、SSO、审计等。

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

- 50+ 企业系统连接器，权限感知搜索与块级引用答案
- agent 循环检索：混合搜索、grep、知识图谱导航、全文阅读
- 通过 MCP 与 Python/Node.js/Go SDK 将上下文提供给外部 agent
- 自托管 Docker Compose 部署，支持自选 LLM 提供商

## 适用场景

- 给 Claude Code/Cursor 等编码助手接入公司内部知识
- 团队统一搜索 Slack、Drive、Jira、GitHub 等分散数据
- 在自有应用中通过 SDK/MCP 嵌入权限过滤的企业检索
- 自托管场景下构建企业 RAG 问答与 no-code agent

## 场景标签

`RAG` `语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3:  An open-source context layer for AI agents and an enterprise search platform
> L43: Connect Slack, Google Drive, GitHub, Microsoft 365, Notion and 50+ other systems. Search across them and get answer
> L66: Questions are answered by an **agent loop**, not a single retrieve-then-generate pass. The agent plans, calls tools
> L125: - 🧠 **Bring Your Own Model, Fully Self-Hostable:** Any LLM provider, deployed in your VPC — data never leaves your

## 星数曲线

```mermaid
xychart-beta
    title "pipeshub-ai/pipeshub-ai 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4090 --> 4205
    line [4099, 4106, 4115, 4122, 4127, 4132, 4136, 4137, 4138, 4142, 4147, 4148, 4160, 4164, 4165, 4168, 4169, 4173, 4177, 4182, 4185, 4187, 4189, 4191, 4196, 4196]
```

2026-11-12 4,099 → 2026-12-11 4,196（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0dca4610332a` · [字段定义](../../DATASET.md)*
