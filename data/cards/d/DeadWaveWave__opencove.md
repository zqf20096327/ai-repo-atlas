# DeadWaveWave/opencove

⭐ 1,658 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/DeadWaveWave/opencove) · 组织维护 · 中文 README

**为 Claude Code/Codex 等 CLI agent 提供无限画布工作区**

面向每天使用 AI 编码 agent 的开发者的空间化开发工作区（Electron + React 桌面应用）：把 AI agent 会话、终端、任务和笔记放在同一无限 2D 画布上，支持并行运行多个 Claude Code 或 Codex 会话、持久化工作区布局与 agent 状态、空间快照存档、全局搜索、基于目录与 git worktree 的项目隔离。提供 macOS/Windows/Linux 安装包、opencove CLI 与可托管 Web UI 的 worker 服务，agent 生成运行时受深度与数量配额限制。当前处于 Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无限 2D 画布承载终端、笔记、任务与 agent 会话
- 并行运行多个 Claude Code / Codex 会话，重启后恢复布局与 agent 状态
- opencove CLI 可读取/停止 agent 节点，spawn 配额限制每棵树深度≤3、活跃 agent 运行时≤6
- Worker 托管实验性 Web UI，支持 LAN 访问与密码登录

## 适用场景

- 并行跑多个 Claude Code / Codex 会话并同屏对比监控
- 把任务计划、笔记和终端输出集中在一个项目工作区
- 在无头服务器上启动 worker，通过浏览器访问画布

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: OpenCove is a **spatial development workspace** for people who work with AI coding agents every day.
> L39: - **🤖 Built for CLI agents**: Optimized for `Claude Code`, `Codex`, and similar terminal-native agent workflows.

## 星数曲线

```mermaid
xychart-beta
    title "DeadWaveWave/opencove 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1635 --> 1660
    line [1646, 1647, 1637, 1650, 1652, 1651, 1652, 1653, 1654, 1655, 1653, 1655, 1656, 1654, 1656, 1657, 1658]
```

2026-11-01 1,646 → 2026-12-04 1,658（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `53ebc7af3e38` · [字段定义](../../DATASET.md)*
