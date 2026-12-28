# vlinx-io/VelaTerm

⭐ 386 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/vlinx-io/VelaTerm) · [官网](https://velaterm.com) · 组织维护 · 中文 README

**统一管理多个编码 agent 会话与分屏终端的桌面应用**

基于 Tauri 2 的原生终端应用，将 Claude Code、Codex、OpenCode 等 agent 作为受管会话运行，提供会话树、分屏、完成通知、配额/上下文监控等管理功能。支持 agent 间通过 vsearch/vrefer/vtell 跨会话通信，Plan/Execute 模式将大任务拆分给多个执行会话并行工作。桌面覆盖 macOS/Windows/Linux，也可通过 HTTPS 在浏览器或 iOS/Android 手机访问同一会话树；内置 Markdown 编辑器、代码审计、Git 集成。安装提供 Homebrew 与官网安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将多个编码 agent 作为受管会话运行，带状态、恢复与自定义启动参数
- agent 跨会话通信：vsearch/vrefer/vtell 命令
- Plan/Execute 模式：planner 拆分任务给并行 executor 会话
- 桌面、浏览器、手机三端访问同一会话树，支持 SSH 与端到端加密

## 适用场景

- 同时管理多个 Claude Code/Codex agent 会话
- 把大任务拆给多个 agent 会话并行执行并自动汇总审查
- 在手机上查看和回复正在运行的 agent 会话
- 通过 SSH 在远程服务器上开发并本地查看会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Manage agent sessions like Codex. Split terminals like iTerm2. VelaTerm keeps both in one native app,
> L26: Claude Code, Codex, OpenCode, Copilot, Cursor, Antigravity, Cline, Pi, Droid, Amp and more. Each one runs as a

## 星数曲线

```mermaid
xychart-beta
    title "vlinx-io/VelaTerm 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 373 --> 387
    line [374, 376, 377, 378, 379, 382, 381, 382, 386, 385, 386, 386]
```

2026-11-29 374 → 2026-12-28 386（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `38c9d45245a6` · [字段定义](../../DATASET.md)*
