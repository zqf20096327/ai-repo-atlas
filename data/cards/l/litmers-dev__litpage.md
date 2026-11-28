# litmers-dev/litpage

⭐ 105 · TypeScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/litmers-dev/litpage) · 组织维护 · 中文 README

**自托管的工作区应用：页面、数据库与可选 AI**

以单个 Node.js 进程和单个 SQLite 文件运行的自托管工作区：块编辑器（41 种块）、带十一种视图的数据库、实时协作编辑、细粒度权限、REST API 与 Webhook，界面提供英文与韩文。AI 功能为可选项——聊天、自定义 agent、AI 块、字段自动填充、会议纪要摘要等，通过用户自行配置的 provider 密钥运行，密钥保存在服务端不下发浏览器；不配置密钥时其余功能照常使用。README 说明其为研究与演示项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Node.js 进程 + 单 SQLite 文件（含全文检索），无需 Postgres/Redis
- 41 种块类型的编辑器与 11 种视图的数据库（含公式、关联、自动化）
- AI 功能可选：自带密钥接入 OpenAI/Anthropic 兼容端点，含定时 agent 与图像生成
- REST API、Webhook 与 MCP 端点，密钥仅存服务端

## 适用场景

- 团队自托管的知识库与项目数据库工作区
- 在自己的服务器上搭建带实时协作的文档平台
- 用自带密钥在工作区内使用 AI 聊天与自动填充

## 场景标签

`知识库管理` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: Litpage is an open-source workspace you run yourself. Write in a block editor, organize pages and teams, track work
> L36: - **AI on your terms.** Chat, custom agents, AI blocks, autofill and meeting-note summaries run on the provider and
> L37:  you configure. Without a key, everything else works.

## 星数曲线

```mermaid
xychart-beta
    title "litmers-dev/litpage 星数(近 14 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-21", "2026-11-28"]
    y-axis "stars" 24 --> 112
    line [36, 61, 76, 83, 87, 94, 96, 99, 31, 102, 103, 104, 105, 105]
```

2026-10-26 36 → 2026-11-28 105（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `e56b7760c6d5` · [字段定义](../../DATASET.md)*
