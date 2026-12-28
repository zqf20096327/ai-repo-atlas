# lalabase/lalabase

⭐ 186 · Ruby · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/lalabase/lalabase) · [官网](https://lalabase.com) · 组织维护

**自托管客户项目管理空间：工单/文档/会议与可溯源 AI 助手**

面向软件开发机构、自由职业者和小型软件公司的自托管项目协作平台，覆盖客户与项目组织、工单看板与列表、按工单计费的时间跟踪、项目文档（含 GitHub 仓库文件夹同步）、会议记录与 AI 摘要。AI 助手跨工单、文档、时间和会议回答问题并引用来源；默认关闭，由用户自选 provider 或本地模型。基于 Rails 8.1 + PostgreSQL/pgvector + Hotwire 构建，通过 Docker Compose 自托管，另提供 MCP server、REST API 与 macOS/Linux 终端客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 助手基于自身项目数据回答并引用来源（工单/评论/会议）
- AI 默认关闭，可选 OpenAI、Anthropic、Gemini、Mistral、IONOS、OVHcloud 或任意 OpenAI 兼容端点
- MCP server 与 REST API 可接入 Claude、Cursor 或自建 agent
- Docker Compose 一键自托管，镜像覆盖 linux/amd64 与 arm64

## 适用场景

- 软件机构把客户拉进同一空间跟踪需求、bug 报告与交付文档
- 按工单逐会话记录可计费工时并导出账单
- 在自有服务器上运行 AI 助手，不让项目数据流向未选择的 provider
- 用 Claude Code 或 Cursor 通过 MCP 读写工单与知识库

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L55: - **AI assistant.** One question across tickets, docs, time and meetings, or about the one ticket
> L57: - **Your data, your AI.** The AI stays off until you switch it on. Then you pick the provider:
> L82: Most teams come from Redmine, Jira, OpenProject, Asana or spreadsheets. The website

## 星数曲线

```mermaid
xychart-beta
    title "lalabase/lalabase 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 160 --> 188
    line [162, 163, 164, 170, 171, 172, 173, 174, 175, 179, 184, 185, 186, 186]
```

2026-11-29 162 → 2026-12-28 186（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d415403aa097` · [字段定义](../../DATASET.md)*
