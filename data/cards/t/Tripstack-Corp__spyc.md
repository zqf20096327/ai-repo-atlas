# Tripstack-Corp/spyc

⭐ 24 · Rust · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/Tripstack-Corp/spyc) · 组织维护

**面向编码 agent 的终端工作区：共享文件管理器+多 agent 标签页**

基于 Rust（ratatui/crossterm）的终端工作区，在键盘驱动的文件管理器旁以标签页运行编码 agent。通过本地 MCP 连接，agent 可查询光标位置、选中文件、暂存区与 worktree，用户按 gf 跳转到 agent 提到的文件。每个标签页为独立进程，支持断开/SSH 掉线后 attach 恢复；标签页状态点与桌面通知提示哪个 agent 在等待。开箱支持 Claude Code、Codex、Antigravity 与 zot，任意终端程序可入标签页。无使用追踪与账号要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 连接使 agent 感知文件选中、光标与 worktree 状态
- 每个 agent 标签页独立进程，detach 后 spyc attach 恢复
- 标签状态点变红+桌面通知标记等待中的 agent
- 开箱支持 Claude Code、Codex、Antigravity、zot，支持 Lua 配置

## 适用场景

- 在终端同时运行多个编码 agent 并追踪哪个需要人工介入
- 选中若干文件后直接向 agent 提问而无需粘贴路径
- SSH 会话中断后恢复仍在运行的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A terminal workspace for coding agents, built around a file commander you share.
> L22: - **They see your working set.** Over a local MCP connection an agent asks spyc what the cursor is on, which files 
> L26: Claude Code, Codex, Antigravity and zot are supported out of the box; any terminal program runs in a tab.

## 星数曲线

```mermaid
xychart-beta
    title "Tripstack-Corp/spyc 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-10", "2026-12-25"]
    y-axis "stars" 20 --> 25
    line [21, 22, 24, 24]
```

2026-11-26 21 → 2026-12-25 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `15e3cd62f1ec` · [字段定义](../../DATASET.md)*
