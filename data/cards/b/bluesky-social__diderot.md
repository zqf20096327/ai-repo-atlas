# bluesky-social/diderot

⭐ 73 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/bluesky-social/diderot) · [官网](https://diderot.dev) · 组织维护

**自托管的企业知识搜索问答服务器：跨 Slack/代码会话/文档作答并附引用**

自托管服务器，把 Slack、Discord、coding-agent 会话、Notion、Linear、GitHub、Zendesk 和 Markdown 文件夹摄取进 Postgres 事件日志并嵌入到 Qdrant；检索采用稠密 ANN 与 Postgres 全文检索经 Reciprocal Rank Fusion 混合，且在权限过滤器下执行；一个 agent 调用 retrieve/list/expand 工具生成带内联引用的回答，通过 Slack/Discord/HTTP API/MCP server 交付。管理经 /admin 界面完成，每个任务可分别指定模型。项目处于活跃开发中，版本间兼容性不保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索：Qdrant 稠密 ANN + Postgres tsvector 全文，Reciprocal Rank Fusion，强制权限过滤
- 以 MCP server 与 HTTP API 形式暴露 retrieve/list/expand/attachment/ask 工具
- 模型提供方可选：OpenAI、Anthropic 或任何 OpenAI 兼容端点（含本地 vLLM/Ollama）
- 事件级权限作用域，搜索按调用者权限过滤

## 适用场景

- 让团队在 Slack 里直接向组织知识库提问并得到带引用的回答
- 把 coding-agent 会话（Claude Code 等）归档并可被检索
- 为自己的 agent 提供统一的知识检索 MCP 后端
- 按权限范围控制各成员可见的私有频道与内容

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L6: Qdrant, and runs an agent that searches that corpus and answers with citations:
> L48: - **Any model provider.** Add OpenAI, Anthropic, or any OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "bluesky-social/diderot 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 62 --> 74
    line [63, 64, 65, 66, 68, 70, 71, 72, 73, 73]
```

2026-12-04 63 → 2027-01-02 73（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5355bd32067e` · [字段定义](../../DATASET.md)*
