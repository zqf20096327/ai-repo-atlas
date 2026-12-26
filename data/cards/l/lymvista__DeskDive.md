# lymvista/DeskDive

⭐ 6,339 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://deskdive.dev/) · 个人维护 · 中文 README

**让 AI 编码代理获得桌面屏幕与鼠标键盘控制能力的 Rust 运行时**

一个原生 Rust 桌面代理运行时，为编码代理提供屏幕捕获、鼠标键盘输入与 HUD 标注能力：通过 stdio MCP 接入 6 种编码代理，或以 agent_shell 启动 14 种前台代理 CLI，也可配合本地 Ollama 离线运行。单一精简二进制（≤21 MiB），默认无需 CUDA 与 API key；内置 PolicyGate、本地 Confirm 门与五角色路由，物理输入会暂停自动化。提供 5 种模式（Standard/Reduced/Unattended/Guide/Watch）与零遥测声明，Wayland 当前仅支持捕获。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 stdio MCP 向 6 种编码代理提供 6 个桌面工具与 workflow_v1 流程
- 本地 Confirm 门与 PolicyGate 位于模型之外，MCP 无法代替点击确认
- 单一 Rust 二进制 14.3-18.1 MiB，支持 X11/Wayland/macOS/Windows 原生后端
- 支持本地 Ollama 环回运行并可设置成本上限阻断云端计费调用

## 适用场景

- 给 Claude Code/Codex 等编码代理添加桌面截图与操作工具
- 用本地模型离线驱动桌面自动化并阻断云端调用
- 在远程无人值守场景外保留本地确认门的人工审批
- 仅观察屏幕并做视觉标注而不注入输入的 Guide 演示

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Give any AI model or coding agent native desktop eyes and hands on Linux, macOS, and Windows.**
> L45: - **Attach to your existing agent, or run standalone.** Plug DeskDive into 6 coding agents over stdio MCP, launch i
> L97: 1. **Give your coding agent desktop tools over MCP**: `deskdive connect claude-code` (also `codex`, `opencode`, `cu

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 6958
    line [140, 2104, 3115, 3893, 4400, 4955, 5363, 5806, 6099, 6339]
```

2026-12-17 140 → 2026-12-26 6,339（+6,199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c8bfdd6a5cf0` · [字段定义](../../DATASET.md)*
