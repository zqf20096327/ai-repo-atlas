# alexsergivan/kwant

⭐ 702 · Rust · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队：机器人互相检查并完成工作**

kwant 是一个自托管的开源应用，打包为单个二进制，内嵌 Rust（Tokio/Axum/SQLite）后端与 React 前端。它提供一组共享聊天的 AI 机器人，机器人之间通过 @mention 交接工作，可定时或独立完成任务；任务只有在 kwant 自身运行检查后才标记为 Verified。支持区分工作与家庭的独立空间、Mission 看板、Inbox 审批与回滚、每月预算限制，可运行在 macOS/Linux/Windows 桌面或服务器。机器人依托用户已有的 Claude、Codex 或 Grok CLI 或自有 API key 运行。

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

- 机器人团队共享聊天，@mention 交接工作并互相检查
- 任务仅由 kwant 自身运行检查后标记 Verified，支持审批、回滚与 Flight School 分级
- 支持多空间隔离、Mission 看板、Inbox 审阅与例程
- 单二进制自托管，支持桌面应用、Docker、手机主屏访问

## 适用场景

- 让一组机器人分工协作完成开发、设计、调研类任务
- 通过审批与二次检查控制机器人产出的可靠性
- 自托管环境中为不同场景建立独立的机器人空间
- 用例程在固定时间自动执行重复工作

## 场景标签

`多智能体` `聊天机器人` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L28: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L30: It's written in Rust (Tokio, Axum, SQLite) with a React web app embedded in the binary.

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 25 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 0 --> 791
    line [13, 14, 15, 16, 361, 454, 494, 540, 522, 556, 594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 702]
```

2026-10-27 13 → 2026-12-01 702（+689）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `fad2fd8a3f85` · [字段定义](../../DATASET.md)*
