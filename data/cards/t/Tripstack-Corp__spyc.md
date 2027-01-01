# Tripstack-Corp/spyc

⭐ 24 · Rust · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/Tripstack-Corp/spyc) · 组织维护

**面向编码 agent 的终端工作区：文件管理器与 agent 共享视图**

基于 Rust 终端（ratatui/crossterm）的工作区，把键盘驱动的文件 commander 与编码 agent、构建任务放在同一界面。通过本地 MCP 连接让 agent 查询光标位置、选中的文件、staged 内容与所在 worktree，gf 跳转到 agent 提及的文件；每个 agent 标签页独立进程运行，断开 SSH 或崩溃后可通过 spyc attach 恢复；标签页用红点与桌面通知提示哪个 agent 等待用户，Space m 可运行 Makefile 目标。支持 Claude Code、Codex、Antigravity、zot 开箱即用，任意终端程序可在标签页运行；无使用追踪与遥测，无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过本地 MCP 让 agent 读取当前选中文件、光标与 worktree 状态
- agent 标签页独立进程，断连或崩溃后 spyc attach 恢复
- 等待中的 agent 标签变红并触发桌面通知
- Claude Code、Codex、Antigravity、zot 开箱即用，任意终端程序可入标签页

## 适用场景

- 在终端同时运行多个编码 agent 并跟踪哪个需要处理
- 选中几个文件后直接向 agent 提问，无需粘贴路径
- 在 agent 旁边运行 Makefile 构建并查看输出

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A terminal workspace for coding agents, built around a file commander you share.
> L24: - **They see your working set.** Over a local MCP connection an agent asks spyc what the cursor is on, which files 
> L31: Claude Code, Codex, Antigravity and zot are supported out of the box; any terminal program runs in a tab.

## 星数曲线

```mermaid
xychart-beta
    title "Tripstack-Corp/spyc 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2027-01-01"]
    y-axis "stars" 20 --> 25
    line [21, 22, 24, 24]
```

2026-12-02 21 → 2027-01-01 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9d71915b9373` · [字段定义](../../DATASET.md)*
