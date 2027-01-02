# codersauce/red

⭐ 344 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**让编码 agent 在其中工作的 Vim 风格终端编辑器**

Rust 编写的模态终端编辑器，开箱即用无配置：提供 Vim/Helix 两套键位、多光标、tree-sitter 语法高亮、多语言 LSP 默认配置、Git 工作区（暂存/提交/rebase/分支管理）、本地索引的 code explore、Markdown 渲染阅读（表格对齐、Mermaid 图绘制）与 Lua 插件系统。AI 部分：Codex、Claude Code、oh-my-pi 可直接在编辑器缓冲区中执行编辑（可撤销、可回放历史），Flare 允许自然语言操作编辑器，支持粘贴截图对话；可用 disable_ai = true 关闭。提供 macOS/Windows/Linux 安装包、Homebrew/Nix/Scoop 及安装脚本，另有 Revide 桌面窗口封装。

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

- Codex/Claude Code/oh-my-pi 可通过编辑器缓冲区直接修改文件，支持撤销与 :AgentHistory 回审
- Alt-g 唤起 Flare 以自然语言操作编辑器，保存或丢弃前会先询问
- Vim 与 Helix 两套键位并存，Helix 行为在 CI 中对照固定版本验证
- 内建 Git 工作区、树状文件浏览、本地索引 code explore 与 Lua 插件 SDK

## 适用场景

- 在终端里用 Vim 键位编辑代码，同时让 Codex/Claude Code 在同一编辑器内改代码、跑测试
- 用自然语言让编辑器完成排版、注释等操作
- 不离开编辑器地 review 分支、暂存 hunk 与管理分支
- 把 Markdown 当文档阅读（表格、Mermaid 图、图片渲染）

## 场景标签

 · 领域:开发者工具/编辑器

## 证据(README 行号)

> L3:  A Vim-style terminal editor that your coding agent works inside.
> L34: Codex, Claude Code and oh-my-pi can edit through Red's own buffers. The change appears in the
> L49: throws something away. Flare needs Codex, Claude Code or oh-my-pi, and `disable_ai = true`

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 285 --> 349
    line [290, 291, 292, 300, 305, 306, 307, 309, 313, 317, 318, 319, 318, 319, 322, 325, 324, 327, 339, 344, 344]
```

2026-12-03 290 → 2027-01-02 344（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `42a57aa1e97d` · [字段定义](../../DATASET.md)*
