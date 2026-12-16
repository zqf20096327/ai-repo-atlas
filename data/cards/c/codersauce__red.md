# codersauce/red

⭐ 317 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**面向开发者的 Vim 风格终端编辑器，集成 AI 代理编辑查看与提交**

Red 是一个 Rust 编写的 Vim 风格终端文本编辑器，开箱即用无需配置。功能覆盖多模式编辑、tree-sitter 语法高亮、LSP、Git 工作区、Markdown 渲染、Lua 插件系统与可配置主题。AI 部分：通过 Codex 或 Claude Code 提供带编辑器上下文的 Agent 对话、内联协助与代码生成提交信息，可用 Alt-f 查看代理编辑、:AgentHistory 回溯或撤销，并支持信任工作区后执行 Codex 原生命令。提供 Homebrew/Nix/Scoop/安装脚本/DEB/RPM 等多种安装方式。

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

- 通过 Codex 或 Claude Code 提供带编辑器上下文的 Agent 工作区与内联协助
- 代理编辑历史可审查、可回退（:AgentHistory），保存前需确认
- Vim 多模式编辑与可选的 Helix 编辑模型
- tree-sitter 高亮、内置 LSP 默认配置、Lua 5.5 插件运行时与 13 个内置插件

## 适用场景

- 在终端中零配置打开文件进行 Vim 风格编辑
- 在编辑器内查看并审查 Codex/Claude Code 的代码修改
- 用 AI 生成提交信息并完成 Git 暂存、提交、变基等操作
- 用 Lua 编写和分发自定义编辑器插件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Red is a Vim-style terminal editor. Open a file and start editing without
> L146: |`Space A`|Ask the agent with editor context|
> L168: **Set up the Agent** with `codex login` or Claude Code.

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 287 --> 319
    line [289, 290, 289, 290, 291, 290, 291, 292, 300, 305, 306, 307, 309, 313, 317]
```

2026-11-17 289 → 2026-12-16 317（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2e2619da140c` · [字段定义](../../DATASET.md)*
