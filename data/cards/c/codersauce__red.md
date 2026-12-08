# codersauce/red

⭐ 300 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**Rust 编写的 Vim 风格终端编辑器，内置编码 Agent 工作区**

单个自包含 Rust 二进制的 Vim 风格终端编辑器，无需配置即可使用。核心能力包括 Vim 模式与动作（可选 Helix 编辑模型）、Tree-sitter 语法高亮、内置 LSP 默认配置、模糊文件搜索、Git 工作区（staging/commit/rebase 等）、Lua 5.5 插件运行时、崩溃恢复与可分离会话。Agent 部分：Agent 面板接入 Codex 或 Claude Code，Agent 通过编辑器事务读写文件（可看到未保存缓冲区与诊断），并提供针对选中代码的 inline 审查/解释/重构；commit 消息可由 Codex 生成。Agent 面板为可选功能，默认后端为 Codex CLI。提供 Homebrew/Nix/Scoop/脚本/DEB/RPM 等多渠道安装与自动更新机制。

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

- Agent 面板接入 Codex 或 Claude Code，Agent 通过编辑器事务读写文件并保存到磁盘
- Vim 模式/动作兼容，可选内置 Helix 编辑模型（默认关闭）
- Tree-sitter 高亮、内置 LSP 默认配置与 first-party Husk 语言服务器
- 内嵌 Lua 5.5 运行时与文件树/搜索/Git/agent 等捆绑插件

## 适用场景

- 在终端中使用 Vim 快捷键编辑并同时与编码 Agent 协作
- 让 Agent 基于打开的缓冲区、诊断与未保存更改修改代码
- 用内置 Git 工作区完成 staging、commit、rebase 等操作
- 需要跨 SSH 断开后恢复编辑会话的场景

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: > The Vim-style terminal editor where your coding agent works through your editor.
> L13: modern code intelligence in one self-contained Rust binary. Red works without
> L14: configuration. The optional Agent pane can use Codex or Claude Code.

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 285 --> 301
    line [286, 288, 289, 290, 289, 290, 291, 290, 291, 292, 300, 300]
```

2026-11-08 286 → 2026-12-08 300（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2606e086b12d` · [字段定义](../../DATASET.md)*
