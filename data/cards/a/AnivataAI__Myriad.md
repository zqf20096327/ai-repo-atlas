# AnivataAI/Myriad

⭐ 151 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/AnivataAI/Myriad) · [官网](https://myriad.you) · 组织维护 · 中文 README

**自托管个人主页与创作工作室：聚合平台数据并运行站点人格角色**

单租户自托管应用，把 GitHub、Steam、Bilibili、网易云音乐等 11 个平台的数据汇入一个 PostgreSQL 数据库，支撑首页报告卡、媒体库与平台报告。站点可配置统一人格角色，带 2.5D 分层立绘（浏览器端播放，服务器无 GPU 推理）、口型同步聊天与按权限执行任务的 Agent（支持 MCP、定时任务）。另提供 Tapp 小应用沙箱、Hugo 静态博客与 ActivityPub 联邦。生产部署走 Docker Compose，内存节省档约 1 GiB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 11 个平台数据到单一 PostgreSQL 数据库
- 站点人格角色：2.5D 分层立绘、口型同步、QQ/Telegram/Discord 群聊接入
- Agent 支持 Chat 与 Work 模式，含记忆、技能、定时任务与 MCP
- Tapp 沙箱小应用：一句话描述生成预览，可导出 .tapp

## 适用场景

- 把自己的 GitHub、Steam、追番、听歌记录聚合到一个个人主页
- 给站点配置一个能聊天、能干活的角色形象
- 自托管博客并接入 ActivityPub 联邦

## 场景标签

`聊天机器人` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L32: **Myriad is a self-hosted personal homepage.** It gathers what you leave on other platforms into one site, and give
> L55: - **Moves in the browser**: the layered upper-body portrait is played live in the browser (Anime2.5DRig); the serve
> L140: Plan, confirm, execute. Memory, skills, scheduled jobs, MCP. Scope is granted permissions.

## 星数曲线

```mermaid
xychart-beta
    title "AnivataAI/Myriad 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 148 --> 151
    line [149, 150, 150]
```

2026-12-31 149 → 2027-01-02 150（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7c08d897602f` · [字段定义](../../DATASET.md)*
