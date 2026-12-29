# puppyone-ai/puppyone-cloud

⭐ 1,268 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/puppyone-ai/puppyone-cloud) · [官网](https://www.puppyone.ai) · 组织维护

**为团队与 agent 托管 Git 项目仓库的云基础设施，可自部署**

puppyone 的云端部分：将项目作为真实 Git 仓库托管，保持在线可用，并控制人员与 agent 的访问权限。所有入口（Web 应用、Git、MCP、CLI、REST API）通过同一版本引擎发布，基于 PostgreSQL 与 S3 存储记录历史，支持审查与回滚。支持组织、角色、邀请与审计日志，可为 agent 托管云上工作区（Early Access）。本仓库含 API、版本引擎与数据库迁移，通过 Docker Compose 自部署。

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

- 每个云项目是真实 Git 仓库，标准 git 客户端可直接 clone/fetch/push
- Web/Git/MCP/CLI/REST 五种入口经同一版本引擎发布，历史统一可回滚
- 每条 MCP、Git 或 CLI 连接有独立凭证，可暂停或撤销
- 支持组织、项目角色、邀请与审计日志的团队协作功能

## 适用场景

- 合上电脑后让团队和 agent 继续访问项目文件
- 为多个 agent 连接分配并管理独立凭证
- 通过 Git、Web、API 混合方式编辑并统一审查历史

## 场景标签

 · 领域:开发工具/云基础设施

## 证据(README 行号)

> L6:  Hosts your projects as Git repositories, keeps them online, and controls which people and agents can reach them.
> L13: puppyone is the folder your agents live in. It runs on your computer and needs no account. Cloud is the optional pa
> L15: Every cloud project is a real Git repository, so each change is recorded and can be rolled back. People and agents 

## 星数曲线

```mermaid
xychart-beta
    title "puppyone-ai/puppyone-cloud 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 1258 --> 1306
    line [1302, 1301, 1262, 1266, 1267, 1268, 1268]
```

2026-11-30 1,302 → 2026-12-29 1,268（-34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fafe0d12d6eb` · [字段定义](../../DATASET.md)*
