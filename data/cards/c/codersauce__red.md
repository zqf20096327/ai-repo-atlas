# codersauce/red

⭐ 318 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**给开发者用的 Vim 风格终端编辑器，内置 AI agent 编辑协作**

Rust 编写的终端模式编辑器，零配置打开文件即可编辑，提供 Vim 动作兼容、可选 Helix 编辑模式、tree-sitter 语法高亮、内置 LSP 默认配置与 Husk 语言服务器。AI 部分：通过 Codex 或 Claude Code CLI 接入 agent 工作区，支持带编辑器上下文的提问、内联辅助、原生编辑的审查/撤销（:AgentHistory）与 Codex 生成的提交信息。安装提供 Homebrew/Nix/Scoop/DEB/RPM/安装脚本与 Windows PowerShell 安装器，另有桌面窗口封装 Revide。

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

- 接入 Codex 或 Claude Code 的持久 agent 工作区，带历史与可撤销的本地编辑审查
- Vim 六模式兼容与可选 Helix 编辑模型（默认关闭，config.toml 开启）
- 内置 Git gutter、hunk 操作与全屏 Git 工作区，支持 Codex 生成提交信息
- 内嵌 Lua 运行时，13 个内置插件，作者 SDK 与 plugin CLI

## 适用场景

- 在终端里用 Vim 键位零配置编辑代码
- 配合 Codex/Claude Code 在编辑器内查看、审查并撤销 AI 修改
- 一站式管理 Git 暂存、提交、分支、rebase
- 用 Lua 编写和安装自定义插件与主题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Red is a Vim-style terminal editor. Open a file and start editing without
> L146: |`Space A`|Ask the agent with editor context|
> L194: - a persistent full Agent workspace and bounded inline assistance with

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 286 --> 322
    line [289, 290, 289, 290, 291, 290, 291, 292, 300, 305, 306, 307, 309, 313, 317, 318, 319, 318, 318]
```

2026-11-21 289 → 2026-12-20 318（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5838fa567831` · [字段定义](../../DATASET.md)*
