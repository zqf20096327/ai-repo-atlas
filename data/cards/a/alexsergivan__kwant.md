# alexsergivan/kwant

⭐ 702 · Rust · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管二进制内的多 bot 协作团队：分工、互检与例行任务**

单二进制自托管应用（Rust + Tokio/Axum/SQLite，内嵌 React 前端），提供多个 AI bot 组成的团队空间：消息按适配 bot 路由、@mention 交接任务、Mission 看板追踪工作，任务需 kwant 自身运行检查后才标记 Verified。支持审批流、双模型二次检查、浏览器页面元素指认、PR 行内批注回传、每 bot 月度 token/费用预算、Telegram 审批与例程调度。依赖用户已有的 Claude/Codex/Grok CLI 或自有 API key。macOS/Linux 提供安装包，服务器用二进制或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bot 团队 @mention 交接与 Mission 看板，任务需 kwant 自跑检查才 Verified
- 另一模型在干净副本上做二次检查，支持 Approve/Send back/Roll back
- 每 bot 月度预算（token 或美元），80% 提醒、100% 暂停
- 集成 Composio 应用、MCP 服务器与 Telegram，支持例程定时任务

## 适用场景

- 自托管一套多 bot 团队处理研究与写作任务
- 给 bot 生成的代码/工作加人工审批与自动复核环节
- 为不同生活/工作场景建立隔离的 bot 空间与账户
- 定时例程让 bot 在你离开时持续执行任务

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L28: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L30: It's written in Rust (Tokio, Axum, SQLite) with a React web app embedded in the binary.

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 0 --> 791
    line [13, 14, 15, 16, 361, 454, 494, 540, 522, 556, 594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702]
```

2026-10-26 13 → 2026-11-30 702（+689）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d165152fe82e` · [字段定义](../../DATASET.md)*
