# DeadWaveWave/opencove

⭐ 1,661 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/DeadWaveWave/opencove) · 组织维护 · 中文 README

**为 AI 编码 agent 提供无限画布式空间工作台**

OpenCove 是一款 Electron 桌面应用，把终端、AI agent 会话、任务与笔记放在同一张无限 2D 画布上，面向每天使用 Claude Code、Codex 等终端型编码 agent 的开发者。支持多 agent 会话并行运行、布局与状态持久化恢复、空间快照归档、全局搜索与工作区隔离（目录/git worktree）。安装方式包括 macOS/Windows/Linux 桌面安装包、独立 CLI 安装脚本与源码构建；另含实验性的 Worker 托管 Web UI 可从浏览器访问。当前处于 Alpha 阶段。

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

- 无限空间画布统一管理终端、agent 会话、任务与笔记
- 针对 Claude Code、Codex 等终端原生 agent 工作流优化
- 工作区持久化与快照归档，重启后恢复布局与 agent 状态
- CLI 提供 agent 编排命令（agent read/stop、配额与节点管理）

## 适用场景

- 并行运行多个 Claude Code 或 Codex 会话并对比监控
- 把任务计划、笔记和终端输出放在同一工作区保持上下文可见
- 在 headless 服务器上启动 Worker 并通过浏览器 Web UI 访问画布

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An infinite canvas for Claude Code, Codex, terminals, tasks, and notes.**
> L24: OpenCove is a **spatial development workspace** for people who work with AI coding agents every day.
> L39: - **🤖 Built for CLI agents**: Optimized for `Claude Code`, `Codex`, and similar terminal-native agent workflows.

## 星数曲线

```mermaid
xychart-beta
    title "DeadWaveWave/opencove 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1635 --> 1663
    line [1637, 1650, 1652, 1651, 1652, 1653, 1654, 1655, 1653, 1655, 1656, 1654, 1656, 1657, 1658, 1661, 1661]
```

2026-11-06 1,637 → 2026-12-06 1,661（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `998b773afa8e` · [字段定义](../../DATASET.md)*
