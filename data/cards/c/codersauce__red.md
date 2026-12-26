# codersauce/red

⭐ 325 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 组织维护

**Rust 编写的 Vim 风格终端编辑器，内置编辑器上下文的 AI agent 集成**

以 Rust 编写的 Vim 风格终端编辑器，开箱即用无需配置，提供多种模式、tree-sitter 语法高亮、内置 LSP 默认配置、原生 Git 工作区与 Lua 插件运行时（13 个内置插件）。编辑模型可在 Vim 与 Helix 之间切换（默认关闭 Helix）。AI 集成部分：通过 Codex 或 Claude Code CLI 提供 agent 工作区、内联辅助与 Codex 生成的 commit message，支持 Alt-f 观看编辑、AgentHistory 回看或回滚修改，内联功能与 commit message 仅支持 Codex。提供 Homebrew/Nix/Scoop、安装脚本、DEB/RPM、PowerShell 安装包及 Revide 桌面预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与 Codex/Claude Code CLI 集成，提供持久 Agent 工作区与内联辅助
- tree-sitter 高亮 16+ 语言并内置多语言 LSP 默认配置
- 原生 Git 操作工作区与 Codex 生成的 commit message
- 嵌入式 Lua 5.5 运行时与 13 个内置插件

## 适用场景

- 在终端中无需配置即可使用 Vim 按键编辑文件
- 让 agent 基于编辑器上下文修改代码并逐行回看回滚
- 在编辑器内完成 Git 暂存、提交、rebase 等操作
- 为编辑器编写 Lua 插件并本地测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Red is a Vim-style terminal editor. Open a file and start editing without
> L146: |`Space A`|Ask the agent with editor context|
> L168: **Set up the Agent** with `codex login` or Claude Code.

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 286 --> 328
    line [289, 290, 291, 290, 291, 292, 300, 305, 306, 307, 309, 313, 317, 318, 319, 318, 319, 322, 325, 325]
```

2026-11-27 289 → 2026-12-26 325（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `956204c06d67` · [字段定义](../../DATASET.md)*
