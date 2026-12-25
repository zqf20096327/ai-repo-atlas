# nexow-ai/kalipso

⭐ 10 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nexow-ai/kalipso) · [官网](https://kalipso.sh) · 组织维护

**给开发者在终端运行多个编程 Agent 的开源 IDE**

基于 WezTerm 与 Ratatui 构建的终端 IDE，由 Rust 单二进制实现，分桌面版（Kalipso）与可在任意终端运行的 kalipso-cli 两个程序。核心是在一个键盘驱动窗口内并排运行 12 种编程 Agent CLI（Claude Code、Codex、Antigravity CLI、OpenCode、Copilot CLI、Aider、Qwen Code、Cursor CLI、Amp、Crush、Goose、Droid）与普通终端，每个会话可各自选用工具、模型与技能。内置文件浏览、编辑器（180+ 语言高亮、Rust/Python/TS 等语言服务器）、Git 图形界面（分支图、Conventional Commits 生成、PR）与崩溃后会话恢复机制。Kalipso 本体无账号、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 种编程 Agent CLI 以标签页并排运行，会话数不限
- Claude Code 可连接编辑器：读取打开文件与选区、以 diff 呈现编辑
- 崩溃/重启后记录各 Agent 状态并批量恢复会话
- Git 集成：分支图、Claude 生成 Conventional Commits 与 PR

## 适用场景

- 在同一窗口并排运行多个编程 Agent 处理不同任务
- 崩溃或重启后恢复各项目中被中断的 Agent 会话
- 终端内完成文件编辑、Git 操作与代码评审

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Multi-agent open-source IDE for the terminal, built with WezTerm and Ratatui. Alternative to Cursor and VS Code: r
> L28: - **Multi-agent, not one assistant.** Twelve coding agents' CLIs run side by side in tabs, as many
> L53: |**What**|WezTerm with a curated config, twenty live-switchable themes and FiraCode Nerd Font. On Linux and macOS i

## 星数曲线

```mermaid
xychart-beta
    title "nexow-ai/kalipso 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fe492969bafa` · [字段定义](../../DATASET.md)*
