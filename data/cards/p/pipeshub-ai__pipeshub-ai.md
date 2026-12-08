# pipeshub-ai/pipeshub-ai

⭐ 4,191 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/pipeshub-ai/pipeshub-ai) · [官网](https://pipeshub.com) · 组织维护 · 中文 README

**为企业与 AI agent 提供跨 50+ 系统的权限感知搜索与引用回答**

PipesHub 是一个开源的企业上下文层平台：通过 50+ 连接器同步 Slack、Google Drive、Jira、Confluence、GitHub、Microsoft 365 等系统的内容与权限，构建索引与知识图谱。回答由 agent 循环产生，结合混合检索、grep 模式匹配、知识图谱导航与全文阅读，每次工具调用按请求者权限过滤，回答附带块级引用。可通过 MCP、Node/Python/Go SDK 被自建 agent 与编码助手调用，支持自托管或使用官方云服务，另提供含多租户、SSO、审计日志的 Enterprise Edition。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 企业系统连接器，实时与定时索引并同步权限
- agent 循环回答：混合检索、grep、知识图谱导航、全文阅读
- 每次工具调用按请求者权限过滤，答案带块级引用
- 通过 MCP server 与 Node/Python/Go SDK 对外提供检索能力

## 适用场景

- 让企业员工跨 Slack、Drive、Jira 等系统统一搜索并获得带引用的回答
- 给 Claude Code 或 Cursor 等编码助手接入公司内部知识
- 在自己的 agent 或应用中嵌入权限过滤的企业检索

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L41:  PipesHub is an open-source platform for connecting AI applications to the knowledge stored across your company's b
> L43: Connect Slack, Google Drive, GitHub, Microsoft 365, Notion and 50+ other systems. Search across them and get answer
> L66: Questions are answered by an **agent loop**, not a single retrieve-then-generate pass. The agent plans, calls tools

## 星数曲线

```mermaid
xychart-beta
    title "pipeshub-ai/pipeshub-ai 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4039 --> 4202
    line [4052, 4071, 4088, 4099, 4106, 4115, 4122, 4127, 4132, 4136, 4137, 4138, 4142, 4147, 4148, 4160, 4164, 4165, 4168, 4169, 4173, 4177, 4182, 4185, 4187, 4189, 4189]
```

2026-11-08 4,052 → 2026-12-08 4,189（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ba09cf8d76cd` · [字段定义](../../DATASET.md)*
