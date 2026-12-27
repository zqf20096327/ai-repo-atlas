# chryzxc/herm

⭐ 72 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**macOS 原生工作区：管理 Hermes Agent 运行与审查**

Herm 是面向 Hermes Agent 的 macOS 14+ 原生客户端，以菜单栏/刘海区形式监控 agent 运行：从屏幕边缘发起对话、并行多会话分栏、审批运行结果、通过 Kanban 与日历排程任务、审查 GitHub PR/Issue 的分屏 diff、与 agent 共享 Chromium 浏览器、连接 iOS/Android 模拟器。通过本地/远程/SSH/Cloud gateway 连接后端，提供 26 种皮肤、语音模式、用量与配额统计。DMG 安装，需另行安装 Hermes Agent。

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

- 刘海区/顶部岛屿提示需审批、运行中与待读回复的会话
- 多 gateway（本地/远程/SSH/Cloud）下监控 bots、Kanban 与自动化排程
- GitHub PR/Issue 审查、分屏 diff 与源码控制视图
- 与 agent 共享浏览器、模拟器标注与截图回传对话

## 适用场景

- 同时运行多个 Hermes Agent 并统一审批与查看结果
- 在 Mac 上审查 agent 提交的 PR 与代码变更
- 用 Kanban 和日历给 agent 分派、排程任务
- 与 agent 共享浏览器调试网页或测试 iOS/Android 应用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **Herm is a native macOS workspace for Hermes Agent.** Start a conversation from the screen edge, return to your wor
> L23: 3. Open Herm and follow the welcome guide to check your connection, choose a bot and customize the notch. To connec
> L66: In **All**, each section scrolls beneath its own fixed header. Choose **Agents & Groups** above the chat list to se

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-23", "2026-12-27"]
    y-axis "stars" 55 --> 72
    line [56, 57, 59, 62, 64, 63, 64, 65, 70, 71]
```

2026-11-28 56 → 2026-12-27 71（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `69be0c9d23b3` · [字段定义](../../DATASET.md)*
