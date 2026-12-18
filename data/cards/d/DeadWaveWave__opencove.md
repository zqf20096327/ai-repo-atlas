# DeadWaveWave/opencove

⭐ 1,682 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/DeadWaveWave/opencove) · 组织维护 · 中文 README

**面向 AI 编码 agent 的无限画布工作台：统一管理会话/终端/任务/笔记**

基于 Electron + React 的空间化开发工作台，将 Claude Code、Codex 等 CLI agent 会话与终端、任务、笔记放在同一张无限 2D 画布上，支持并行运行多个 agent 会话、全局搜索、工作区持久化与 Space 存档快照。0.6.0 起提供 opencove CLI 与 Worker 服务器，agent 可经命令行读取画布、排布窗口并在终端执行命令，权限分 Operator/Collaborator 两级。桌面版覆盖 macOS（13+）、Windows、Linux，macOS 构建未签名需手动解除隔离。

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

- 无限画布统一排布 agent 会话、终端、任务与笔记
- opencove CLI 让 agent 读写画布、创建节点并在终端跑命令，权限分级
- 工作区持久化与 Space 存档，重启后恢复视口/布局/终端输出
- 桌面安装包（macOS/Windows/Linux）+ 独立 CLI/Worker 服务器与实验性 Web UI

## 适用场景

- 并行开多个 Claude Code/Codex 会话并同屏对比监控
- 把任务计划、笔记与终端输出放在同一工作区保持上下文可见
- 多项目间切换而不丢失布局与执行历史
- 在无头服务器上跑 Worker，用浏览器访问画布

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: OpenCove is a **spatial development workspace** for people who work with AI coding agents every day.
> L26: Instead of burying work inside tabs, sidebars, and long chat threads, OpenCove puts your **AI agents**, **terminals
> L39: - **🤖 Built for CLI agents**: Optimized for `Claude Code`, `Codex`, and similar terminal-native agent workflows.

## 星数曲线

```mermaid
xychart-beta
    title "DeadWaveWave/opencove 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 1649 --> 1685
    line [1652, 1653, 1654, 1655, 1653, 1655, 1656, 1654, 1656, 1657, 1658, 1661, 1664, 1674, 1676, 1679, 1682, 1682]
```

2026-11-19 1,652 → 2026-12-18 1,682（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `61ae6b03043c` · [字段定义](../../DATASET.md)*
