# litmers-dev/litpage

⭐ 109 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/litmers-dev/litpage) · 组织维护

**自托管的页面、数据库与 AI 一体化工作区**

以单个 Node.js 进程加单个 SQLite 文件运行的开源自托管工作区：提供 41 种块类型的块编辑器、支持 11 种视图（表格/看板/日历/时间线/图表等）的类型化数据库、WebSocket 实时多人协作、细粒度权限与团队管理。AI 功能（对话、自定义 agent、写作助手、数据库自动填充、会议纪要摘要、图像生成）为可选项，需自备 provider API key 在服务端配置；不配置 key 时其余功能照常运行。提供 REST API、webhooks 与 MCP 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Node.js 进程 + 单 SQLite 文件（node:sqlite 全文搜索），无需 Postgres/Redis
- 块编辑器 41 种块类型，数据库 11 种视图、公式/关联/自动化
- 可选 AI：自带 key 配置 openai/anthropic 兼容端点，key 不下发浏览器
- REST API、HMAC 签名 webhooks 与 MCP 端点

## 适用场景

- 团队自托管的知识库与项目数据库
- 不依赖外部 SaaS 的协作文档与任务看板
- 用自己的 LLM key 给工作区加对话与 agent 能力

## 场景标签

`知识库管理` `AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L18: Litpage is an open-source workspace you run yourself. Write in a block editor, organize pages and teams, track work
> L37: - **AI on your terms.** Chat, custom agents, AI blocks, autofill and meeting-note summaries run on the provider and
> L38:  you configure. Without a key, everything else works.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `1724250b18f8` · [字段定义](../../DATASET.md)*
