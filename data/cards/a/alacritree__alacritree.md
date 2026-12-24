# alacritree/alacritree

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/alacritree/alacritree) · 个人维护

**面向开发者的 Git worktree 工作区终端，基于 Alacritty 分叉**

基于 Alacritty 终端模拟器的原生终端分叉，将 Git worktree 作为一级工作区：侧栏列出项目与 worktree、每个 worktree 独立会话、右侧 Git 状态面板、每工作区 Markdown 草稿本。围绕 AI agent 协作：新 worktree 复制 CLAUDE.md/AGENTS.md 等助手配置，提供 stdio MCP 服务器与 CLI，让 LLM agent 列项目、开 shell、输入文本、读取屏幕输出。提供 Linux/macOS/Windows 预编译包，兼容 alacritty.toml 配置，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- worktree 侧栏管理，每个工作区独立持久终端会话
- MCP 服务器与 CLI：agent 可创建 worktree、操作并读取终端屏幕
- 兼容 alacritty.toml，深层合并 alacritree.toml 扩展配置
- 提供 Linux/macOS/Windows 预编译二进制与多包管理器安装

## 适用场景

- 按 worktree 并行管理多个功能分支的开发会话
- 让 Claude Code 等 agent 通过 MCP 驱动终端执行任务
- 在 Windows 上运行 WSL 发行版内的项目

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5:  A native terminal that turns Git worktrees into first-class workspaces, built on Alacritty.
> L121: Alacritree can be driven by an LLM agent over the Model Context Protocol. `alacritree mcp` starts a stdio MCP serv
> L20: No Chromium, no bundled agents, no telemetry. No company behind it, and there never will be.

## 星数曲线

```mermaid
xychart-beta
    title "alacritree/alacritree 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-18", "2026-12-24"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-25 19 → 2026-12-24 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `396d1f41680c` · [字段定义](../../DATASET.md)*
