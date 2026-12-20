# zgs225/pi2.nvim

⭐ 26 · Lua · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zgs225/pi2.nvim) · 个人维护

**Neovim 编码 agent 插件：聊天、diff 审查、会话与子 agent**

基于 pi 引擎的 Neovim 插件，通过 RPC 驱动 `pi --mode rpc` 并补足编辑器侧能力：agent 独占标签页、双向 diff 审查编辑、每标签页会话与子会话、隔离 git worktree 并行工作。支持 @文件/行区间/git-diff 上下文、slash 命令、图片附件、todo 面板、注意力队列与 OSC 7501 终端状态。模型与 provider 凭据配置在引擎侧 `~/.pi/agent/settings.json`。依赖 Neovim 0.10+ 与 pi CLI 0.65.2+。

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

- 双向 diff 审查：可编辑、加注、接受或拒绝 agent 的编辑（经 contrib 扩展启用）
- 父会话派生子会话，各自模型与思考级别，实时查看器与 dispatch/wait 控制
- `:PiNewTab worktree=` 为对话提供隔离 git checkout
- 通过 OSC 7501 将运行状态输出到终端标签页

## 适用场景

- 在 Neovim 中与编码 agent 对话并审查其改动后再落盘
- 用隔离 worktree 并行推进多个 agent 会话
- 给 agent 附加图片与精确文件区间作为上下文

## 场景标签

`编码 Agent` `代码审查` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L8: # π² — a coding agent for Neovim
> L14: **π²** (pi2.nvim) is a coding agent for Neovim, built on the pi engine. It drives `pi --mode rpc` and supplies what
> L146: ## Models & providers

## 星数曲线

```mermaid
xychart-beta
    title "zgs225/pi2.nvim 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-19", "2026-12-20"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-21 25 → 2026-12-20 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e7dc509d0c00` · [字段定义](../../DATASET.md)*
