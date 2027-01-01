# codersauce/red

⭐ 344 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**给编码 agent 使用的 Vim 风格终端模态编辑器**

Rust 编写的 Vim 风格终端模态编辑器，零配置打开文件即编辑。核心机制是让 Codex/Claude Code 等 CLI agent 通过编辑器自身的 buffer 修改文件，改动进入 undo 历史，支持截图粘贴与 agent 对话、终端内运行构建与测试。编辑器本体提供 Vim/Helix 键位、tree-sitter 高亮、LSP 默认配置、Lua 插件系统、Git 工作区与 Markdown 渲染；AI 功能可通过 disable_ai 配置关闭。跨 macOS/Windows/Linux 提供 Homebrew、Nix、Scoop、DEB/RPM 安装器，另有 Revide 桌面版。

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

- Codex 与 Claude Code 通过编辑器 buffer 编辑文件，改动可撤销与回溯
- Flare 自然语言控制编辑器（依赖 Codex 或 Claude Code，可关闭）
- Vim/Helix 双键位、tree-sitter 高亮与多语言 LSP 默认配置
- Git 工作区分支对比、暂存、rebase 与 Lua 插件 SDK

## 适用场景

- 在终端里用 Vim 键位编辑并让 agent 在同一编辑器内改代码
- 在 agent 修改代码时保持光标位置并逐条回看/回退改动
- 在编辑器内完成分支 diff 审查与提交管理
- 在终端中阅读渲染后的 Markdown 与 Mermaid 图

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  A Vim-style terminal editor that your coding agent works inside.
> L49: throws something away. Flare needs Codex or Claude Code, and `disable_ai = true`

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 285 --> 349
    line [290, 291, 292, 300, 305, 306, 307, 309, 313, 317, 318, 319, 318, 319, 322, 325, 324, 327, 339, 344]
```

2026-12-02 290 → 2027-01-01 344（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `730890fdd06e` · [字段定义](../../DATASET.md)*
