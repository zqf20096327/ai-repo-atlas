# litmers-dev/litpage

⭐ 109 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/litmers-dev/litpage) · 组织维护 · 中文 README

**自托管的一体化页面/数据库/AI 工作区**

单 Node.js 进程加单个 SQLite 文件的自托管工作区应用，提供块编辑器（41 种块类型）、带 11 种视图的数据库、实时多用户协作、细粒度权限、发布站点和 REST API/Webhook/MCP 端点。AI 功能为可选模块：用户配置自己的 OpenAI 或 Anthropic 兼容端点密钥后启用聊天、自定义 Agent、AI 块、数据库自动填充等；无密钥时其余功能照常运行。部署支持 Docker 或 pnpm 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单进程 + 单 SQLite 文件的自托管架构，无需 Postgres/Redis
- 块编辑器、11 种数据库视图、实时协作与字段级权限
- 自带密钥的 AI：聊天、定时/触发式自定义 Agent、AI 块、自动填充
- REST API、Webhook 与 MCP 端点供 AI 客户端接入

## 适用场景

- 自托管搭建团队 wiki 与项目数据库工作区
- 用自己的 LLM API key 在工作区内获得问答与写作辅助
- 通过 MCP 让本地 AI 客户端搜索和编辑页面

## 场景标签

`知识库管理` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L37: - **AI on your terms.** Chat, custom agents, AI blocks, autofill and meeting-note summaries run on the provider and
> L81: - **AI** (optional): chat with workspace search, custom agents with triggers and schedules, a writing assistant, AI
> L18: Litpage is an open-source workspace you run yourself. Write in a block editor, organize pages and teams, track work

## 星数曲线

```mermaid
xychart-beta
    title "litmers-dev/litpage 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 104 --> 110
    line [105, 106, 108, 109, 109]
```

2026-12-02 105 → 2026-12-31 109（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d262abdcf6ae` · [字段定义](../../DATASET.md)*
