# puppyone-ai/puppyone-cloud

⭐ 1,270 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/puppyone-ai/puppyone-cloud) · [官网](https://www.puppyone.ai) · 组织维护

**为团队与 agent 托管 Git 项目的基础设施**

puppyone 的云端基础设施仓库：把项目托管为真实 Git 仓库，Web 应用、Git、MCP、CLI、REST API 五种入口经由统一访问控制与版本引擎发布，写入 PostgreSQL 与 S3；支持组织、角色、邀请、审计日志，以及可独立撤销的 agent 凭证。本仓库含 API、版本引擎与数据库迁移（Python 3.12/FastAPI、Supabase），Web 客户端在单独仓库。提供 Docker Compose 自托管流程与可选服务（运营方出资推理、屏幕中继、Linux workbench）。托管云端 agent workspace 标注为 Early Access。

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

- Web/Git/MCP/CLI/REST 五入口经同一版本引擎发布，可审查回滚
- 每个 MCP/Git/CLI 连接有独立凭证，可暂停或撤销
- 接入 GitHub、Gmail、Google Drive/Docs/Sheets/Calendar、Search Console 等外部来源
- 提供 Docker Compose 自托管栈与验证/升级脚本

## 适用场景

- 让团队和 agent 通过 Git/MCP 协作编辑同一项目并保留完整历史
- 自托管一套带审计与权限的项目托管服务
- 关闭笔记本后让 agent workspace 继续运行

## 场景标签

 · 领域:开发协作/基础设施

## 证据(README 行号)

> L6:  Hosts your projects as Git repositories, keeps them online, and controls which people and agents can reach them.
> L13: puppyone is the folder your agents live in. It runs on your computer and needs no account. Cloud is the optional pa
> L31: - **Connects your agents.** Each MCP, Git or CLI connection has its own credential that you can pause or revoke.

## 星数曲线

```mermaid
xychart-beta
    title "puppyone-ai/puppyone-cloud 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1258 --> 1306
    line [1302, 1301, 1262, 1266, 1267, 1268, 1270, 1270]
```

2026-12-02 1,302 → 2026-12-31 1,270（-32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `8aa9237af6fe` · [字段定义](../../DATASET.md)*
