# puppyone-ai/puppyone-cloud

⭐ 1,262 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/puppyone-ai/puppyone-cloud) · [官网](https://www.puppyone.ai) · 组织维护

**给团队和 AI agent 的云端项目托管：以 Git 仓库形式保持在线**

puppyone 的云端基础设施仓库，包含 API（Python 3.12/FastAPI）、Next.js Web 应用、版本引擎与数据库迁移。将项目以真实 Git 仓库托管，人和 agent 通过 Web、Git、MCP、CLI 或 REST API 访问；所有入口经同一 Access 与版本引擎发布，写入 PostgreSQL 与 S3，支持审计、回滚与按连接粒度的凭证管理。Docker Compose 自托管栈目前不含 MCP、文件上传与 agent 运行等需额外 worker 的功能，托管 agent 工作区为 Early Access。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个云项目是真实 Git 仓库，标准 git 客户端即可克隆/推送
- Web 编辑、Git 推送与 API 写入经同一版本引擎，保持单一历史
- MCP、Git、CLI 连接各有独立凭证，可暂停或吊销
- 支持组织、项目角色、邀请与审计日志

## 适用场景

- 让 agent 与团队成员协作维护持续在线的项目
- 以 Git 历史追溯并回滚人或 agent 的每次改动
- 自托管团队项目托管并统一审计各入口访问

## 场景标签

 · 领域:开发工具/agent 基础设施

## 证据(README 行号)

> L13: puppyone is the folder your agents live in. It runs on your computer and needs no account. Cloud is the optional pa
> L15: Every cloud project is a real Git repository, so each change is recorded and can be rolled back. People and agents 
> L17: This repository contains that infrastructure: the API, the Cloud web app, the version engine and the database migra

## 星数曲线

```mermaid
xychart-beta
    title "puppyone-ai/puppyone-cloud 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1258 --> 1306
    line [1300, 1301, 1302, 1301, 1262, 1262]
```

2026-11-18 1,300 → 2026-12-17 1,262（-38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `2921abd7aa04` · [字段定义](../../DATASET.md)*
