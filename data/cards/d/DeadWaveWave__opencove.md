# DeadWaveWave/opencove

⭐ 1,684 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/DeadWaveWave/opencove) · 组织维护 · 中文 README

**把 AI 编码 agent、终端、任务和笔记放在同一无限画布的工作台**

OpenCove 是一个基于 Electron + React 的桌面工作区，将 AI agent 会话、终端、任务与笔记放到同一无限 2D 画布上，使并行工作状态可见、可恢复。支持同时运行多个 Claude Code 或 Codex 会话，提供持久化工作区、空间归档快照、全局搜索、git worktree 项目隔离，以及 Web UI 浏览器访问。另提供 opencove CLI 供 agent 与人脚本化操作画布节点。当前处于 Alpha 阶段，面向早期采用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无限空间画布：agent 会话、终端、任务、笔记同屏管理
- 面向 CLI agent 工作流（Claude Code、Codex）优化
- 工作区持久化与空间归档快照，重启后恢复布局与 agent 状态
- opencove CLI 支持 JSON 输出、--dry-run 与 agent 权限控制

## 适用场景

- 在同一画布上并行运行多个 Claude Code / Codex 会话
- 跨项目切换时不丢失布局与执行历史
- 通过浏览器在局域网其他设备上访问画布
- 让 agent 通过 CLI 脚本在画布上创建节点、跑命令、读结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: OpenCove is a **spatial development workspace** for people who work with AI coding agents every day.
> L39: - **🤖 Built for CLI agents**: Optimized for `Claude Code`, `Codex`, and similar terminal-native agent workflows.

## 星数曲线

```mermaid
xychart-beta
    title "DeadWaveWave/opencove 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1650 --> 1687
    line [1654, 1655, 1653, 1655, 1656, 1654, 1656, 1657, 1658, 1661, 1664, 1674, 1676, 1679, 1682, 1683, 1684, 1684]
```

2026-11-22 1,654 → 2026-12-21 1,684（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `caec9eb69de0` · [字段定义](../../DATASET.md)*
