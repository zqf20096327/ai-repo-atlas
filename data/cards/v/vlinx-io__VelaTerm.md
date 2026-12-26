# vlinx-io/VelaTerm

⭐ 386 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/vlinx-io/VelaTerm) · [官网](https://velaterm.com) · 组织维护

**统一管理编码 Agent 会话与分屏终端的原生应用**

基于 Tauri 2 的原生终端应用，将多种编码 Agent（Claude Code、Codex、OpenCode 等）作为可管理会话运行，提供会话树组织、伪终端后台保活、分屏、命令/路径补全、完成通知与用量面板。支持子会话派生（vspawn）、跨会话通信（vsearch/vrefer/vtell）、Plan/Execute 多会话协作、会话知识库（vkb）与内置代码审计工作流。提供 macOS/Windows/Linux 桌面端，并可通过 SSH、HTTPS 浏览器或 iOS/Android 手机端远程访问同一会话树。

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

- 以托管会话方式运行多种编码 Agent，支持会话树、后台保活与分屏
- 跨会话工具 vsearch/vrefer/vtell 与子会话派生 vspawn
- Plan/Execute 模式将大任务拆分给 planner 与多个 executor 会话
- 桌面、浏览器（HTTPS 端到端加密）与手机 App 三种远程访问方式

## 适用场景

- 在一个窗口里同时管理多个 Claude Code / Codex 会话
- 把大任务拆给多个 agent 会话并行执行并自动汇总评审
- 通过手机或浏览器远程查看并回复本地 agent 会话
- 用 vkb 让 agent 在行动前查询会话知识与本地笔记

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L7: Manage agent sessions like Codex. Split terminals like iTerm2. VelaTerm keeps both in one native app,
> L26: Claude Code, Codex, OpenCode, Copilot, Cursor, Antigravity, Cline, Pi, Droid, Amp and more. Each one runs as a

## 星数曲线

```mermaid
xychart-beta
    title "vlinx-io/VelaTerm 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 369 --> 387
    line [370, 372, 374, 376, 377, 378, 379, 382, 381, 382, 386, 385]
```

2026-11-27 370 → 2026-12-26 385（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `bc358b097c2e` · [字段定义](../../DATASET.md)*
