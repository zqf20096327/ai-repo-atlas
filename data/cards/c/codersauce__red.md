# codersauce/red

⭐ 327 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**面向编码者的 Vim 风格终端编辑器，内置编码 agent 协作**

用 Rust 编写的模态终端编辑器，打开文件即可编辑、无需配置。核心 AI 机制：Codex 与 Claude Code 可通过编辑器自身 buffer 进行修改，编辑即时显示、可撤销、可回放（AgentHistory）；Agent 可在编辑器内终端运行构建与测试；Flare 功能允许用自然语言指挥编辑器执行操作，依赖 Codex 或 Claude Code 且可用 disable_ai 关闭。另提供 Vim/Helix 双键位、Git 工作区、tree-sitter 高亮与 Lua 插件系统；Flare 与桌面版 Revide 在部分平台有限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Codex/Claude Code 通过编辑器 buffer 直接编辑，支持撤销与历史回放
- Flare 自然语言操作编辑器，可用 disable_ai 关闭
- Git 工作区支持分支对比、暂存、rebase 与 stash 管理
- Vim/Helix 双编辑模型及 15 种 Mermaid 图渲染

## 适用场景

- 在终端里用 Vim 键位写代码并让 agent 在同一编辑器内改代码、跑测试
- 用自然语言让编辑器完成布局调整或批量注释等操作
- 不离开编辑器完成分支审查与提交

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A Vim-style terminal editor that your coding agent works inside.
> L49: throws something away. Flare needs Codex or Claude Code, and `disable_ai = true`

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 287 --> 330
    line [291, 290, 291, 292, 300, 305, 306, 307, 309, 313, 317, 318, 319, 318, 319, 322, 325, 324, 327]
```

2026-11-29 291 → 2026-12-28 327（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `faf2227576a8` · [字段定义](../../DATASET.md)*
