# chryzxc/herm

⭐ 70 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**为 Hermes Agent 提供的 macOS 原生工作台客户端**

Herm 是 macOS 14+ 的原生 Swift 应用，作为 Hermes Agent 的本地工作区：通过刘海/灵动岛查看需审批或已完成的运行，最多三列分栏聊天，检查器展示每步工具调用、子代理、令牌与耗时；内置 Chromium 浏览器共享、iOS/Android 模拟器标注、GitHub PR/Issue 审查与分栏 diff、看板任务、日历定时运行与用量统计。连接本地、远程、SSH 或 Cloud 网关，应用本身无遥测；非官方社区项目。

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

- 刘海/灵动岛显示会话审批、运行状态与 provider 配额
- 分栏聊天加检查器：Timeline 工具调用、子代理、令牌与费用统计
- 与 agent 共享 Chromium 浏览器，支持 iOS/Android 模拟器截图标注
- GitHub PR/Issue 审查、看板任务与定时自动化

## 适用场景

- 在一个桌面工作区同时监控和审批多个 agent 运行
- 通过 split diff 审查 agent 产生的 GitHub 变更
- 把任务分配给不同网关上的 bot 并用看板和日历跟踪

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: **Herm is a native macOS workspace for Hermes Agent.** Start a conversation from the screen edge, return to your wor
> L130: Hermes Agent runs the agents and owns sessions, profiles, memory and schedules. Herm keeps local preferences, queu

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-23", "2026-12-25"]
    y-axis "stars" 52 --> 71
    line [53, 55, 56, 57, 59, 62, 64, 63, 64, 65, 70, 70]
```

2026-11-26 53 → 2026-12-25 70（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ce3d4955affa` · [字段定义](../../DATASET.md)*
