# codersauce/red

⭐ 325 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**给编码 agent 使用的 Vim 风格模态终端编辑器**

Rust 编写的模态终端编辑器，无配置即可打开文件编辑，同时支持 Vim 键位与 Helix 键位、多光标、会话脱离重连与崩溃恢复、tree-sitter 高亮与语言服务器默认配置、Lua 插件系统，以及内置的 Git 工作区（暂存、提交、rebase、分支管理）和基于本地索引的代码 explore。agent 集成方面：Codex 与 Claude Code 可通过 Red 自身 buffer 编辑文件，改动可撤销、可经 :AgentHistory 审查回退，支持行内辅助（需 Codex）与提交信息生成；agent 通过 codex login 或 Claude Code 设置。macOS/Windows/Linux 提供安装包，另有 Revide 桌面预览版。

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

- Codex/Claude Code 经 Red 自身 buffer 编辑，改动可撤销与 :AgentHistory 回退
- Vim 键位与 Helix 键位双编辑模型，含多光标
- 内置 Git 工作区与基于本地索引、无需语言服务器的代码 explore
- Lua 插件系统与语言包扩展机制

## 适用场景

- 在终端里用 Vim 键位写代码并让 agent 在编辑器内直接改文件
- 不离开编辑器完成分支审查、暂存与提交
- 阅读 Markdown 文档时获得表格对齐与图片渲染

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A Vim-style terminal editor that your coding agent works inside.
> L36: Codex and Claude Code can edit through Red's own buffers. The change appears in the
> L82: - **Vim keys**, with multiple cursors on `Ctrl-n`. The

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f31a57d69de0` · [字段定义](../../DATASET.md)*
