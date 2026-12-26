# pipeshub-ai/pipeshub-ai

⭐ 4,226 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/pipeshub-ai/pipeshub-ai) · [官网](https://pipeshub.com) · 组织维护

**企业 AI 搜索与 agent 上下文层：30+ 来源的权限感知检索**

开源的企业上下文层平台：通过 50+ 连接器同步 Slack、Google Drive、Jira、GitHub、Microsoft 365 等业务系统内容及其权限，经索引管线分块嵌入并构建知识图谱。回答由 agent 循环产出——混合检索、grep 模式匹配、图谱导航与全文阅读循环调用，每次工具调用按请求者权限过滤，答案带块级引用。面向员工提供搜索问答，面向 agent 通过 MCP 与 Node.js/Python/Go SDK 开放同一上下文，支持自托管或云版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 企业系统连接器，实时与定时索引
- agent 循环回答：混合检索、grep、知识图谱导航、全文阅读
- 每次工具调用按源系统权限校验，块级引用并去除编造引用
- Node.js/Python/Go SDK 与 MCP 接入，自托管或云

## 适用场景

- 企业内部跨 Slack、Drive、Jira、GitHub 统一搜索与问答
- 让 Claude Code 或 Cursor 安全访问公司知识库并带引用回答
- 自建 agent 通过 MCP/SDK 接入带权限过滤的企业检索
- 自托管部署并自带模型（BYOM）保持数据不出内网

## 场景标签

`RAG` `知识图谱` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L43: Connect Slack, Google Drive, GitHub, Microsoft 365, Notion and 50+ other systems. Search across them and get answer
> L66: Questions are answered by an **agent loop**, not a single retrieve-then-generate pass. The agent plans, calls tools
> L236: over MCP for any compatible client, or through the SDKs when you are calling it

## 星数曲线

```mermaid
xychart-beta
    title "pipeshub-ai/pipeshub-ai 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4158 --> 4232
    line [4164, 4165, 4168, 4169, 4173, 4177, 4182, 4185, 4187, 4189, 4191, 4196, 4199, 4205, 4208, 4209, 4213, 4214, 4215, 4217, 4221, 4222, 4224, 4226]
```

2026-11-27 4,164 → 2026-12-26 4,226（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `69dea7fa528f` · [字段定义](../../DATASET.md)*
