# danielnadar75/vix

⭐ 13 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/danielnadar75/vix) · 个人维护

**面向 AI 时代的 Rust 编写终端 Vim 编辑器**

用 Rust 从零编写的终端 TUI 编辑器，实现 Vim 操作语法（motions、text objects、operators、寄存器、搜索替换），基于 ratatui 渲染，内置 Tree-sitter 语法高亮（11 种语言）、PTY 终端缓冲、统一全局搜索与 5 套配色主题。架构分为 vix-core（serde Command 总线）、vix-tui、CLI 三层。面向希望在终端中同时编辑代码并管理 AI Agent CLI 会话的用户，支持 macOS/Linux 预编译二进制与 Cargo 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Vim 操作语法：motions/text objects/operators/寄存器/搜索替换
- Tree-sitter 语法高亮，内置 11 种语言
- :agent 打开标记为 AI Agent 的 PTY 会话，自动识别 claude/aider/codex 等 CLI
- 跨文件、缓冲与 Agent/Terminal 滚动回放的统一全局搜索

## 适用场景

- 在终端里用 Vim 键位编辑多文件项目
- 同时管理多个 AI Agent CLI 会话并搜索其输出
- 查看编辑器的渲染延迟性能遥测

## 场景标签

 · 领域:开发者工具/终端编辑器

## 证据(README 行号)

> L3: A scratch-built Rust Vim-native TUI for the AI era. `vix` leverages the native Ghostty/Kitty Keyboard Protocol, feat
> L218: |`:agent [cmd]`|Open a PTY session tagged as an AI Agent (known CLIs like `claude`, `agy`, `codex`, `aider`, `open

## 星数曲线

```mermaid
xychart-beta
    title "danielnadar75/vix 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-18 13 → 2026-12-23 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `497a8a2e38af` · [字段定义](../../DATASET.md)*
