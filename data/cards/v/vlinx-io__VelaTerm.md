# vlinx-io/VelaTerm

⭐ 377 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/vlinx-io/VelaTerm) · [官网](https://velaterm.com) · 组织维护

**多 agent 会话管理+终端分屏的开发环境，桌面/浏览器/手机可用**

基于 Tauri 2 的原生终端应用，将主流编码 agent（Claude Code、Codex、OpenCode 等）作为受管会话运行，提供 iTerm2 式分屏、会话树、桌面通知与用量面板。跨会话通信通过 vsearch/vrefer/vtell/vspawn/vkb 等命令实现；Plan/Execute 模式可将大任务拆给多个并行 executor 会话。支持 SSH 远程、HTTPS 浏览器访问与 iOS/Android 手机端；macOS 可用 Homebrew 安装，也可从源码构建。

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

- 以受管会话方式运行 Claude Code、Codex、OpenCode 等 11+ 个编码 agent
- vsearch/vrefer/vtell 实现跨会话搜索、读取与消息互通
- Plan/Execute 模式：planner 拆分任务，executor 在独立 worktree 并行执行
- 内置 SSH 远程连接、HTTPS 端到端加密浏览器访问与 iOS/Android 应用

## 适用场景

- 在一个窗口里同时管理多个编码 agent 会话
- 把大型任务拆给多个 agent 并行执行并统一审查
- 通过手机或浏览器远程查看和回复本地 agent 会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Manage agent sessions like Codex. Split terminals like iTerm2. VelaTerm keeps both in one native app,
> L26: Claude Code, Codex, OpenCode, Copilot, Cursor, Antigravity, Cline, Pi, Droid, Amp and more. Each one runs as a

## 星数曲线

```mermaid
xychart-beta
    title "vlinx-io/VelaTerm 星数(近 19 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06"]
    y-axis "stars" 307 --> 383
    line [313, 337, 339, 342, 346, 347, 349, 352, 353, 354, 355, 360, 368, 370, 372, 374, 376, 377, 377]
```

2026-11-06 313 → 2026-12-06 377（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0467a9103a84` · [字段定义](../../DATASET.md)*
