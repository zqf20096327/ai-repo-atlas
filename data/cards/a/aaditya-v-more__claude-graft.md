# aaditya-v-more/claude-graft

⭐ 116 · Swift · MIT · 推送 2026-11-29 · [GitHub](https://github.com/aaditya-v-more/claude-graft) · [官网](https://graft.aadityamore.com/) · 个人维护

**在 Mac/Windows 同时运行多个 Claude Desktop 账户并共享额度**

桌面工具：为每个 Claude 账户开一个独立的 Claude Desktop 实例，各自保持登录，通过菜单栏/任务栏查看各账户的五小时与每周用量。核心机制是共享用量：当一个账户触达限额，Claude Code 在同一对话中续用下一个账户，对话与文件保持在原位。另提供账户自动轮换启动计划、跨账户汇聚的 artifacts/projects/chats 视图，以及在任意 Mac 应用中调用 Claude 自带听写。需先安装 Claude Desktop；共享用量功能要求 macOS 15，Auto-start 与听写目前仅限 Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账户并行的 Claude Desktop 实例，各自持久登录
- 账户触达五小时/周限额时 Claude Code 在同一对话续用下一账户
- 菜单栏/任务栏展示各账户用量与当前应答账户
- 按时间计划自动轮换账户启动，并把 Claude 听写扩展到任意 Mac 应用

## 适用场景

- 同时管理多个 Claude 账户的日常使用
- 一个账户限额后让 Claude Code 无缝切换继续对话
- 在菜单栏一览各账户用量

## 场景标签

 · 领域:开发者工具/桌面工具

## 证据(README 行号)

> L21: Every Claude account gets its own Claude Desktop, all open at once and each
> L48: **Shared usage.** As an account nears its limit, Claude Code carries on with the

## 星数曲线

```mermaid
xychart-beta
    title "aaditya-v-more/claude-graft 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 56 --> 121
    line [61, 62, 63, 64, 61, 68, 71, 73, 74, 76, 77, 79, 92, 95, 96, 97, 98, 101, 106, 109, 110, 112, 116, 116]
```

2026-10-28 61 → 2026-11-30 116（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ee2c30056540` · [字段定义](../../DATASET.md)*
