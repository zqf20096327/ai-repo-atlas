# danielnadar75/vix

⭐ 13 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/danielnadar75/vix) · 个人维护

**面向 AI 工作流的 Rust 终端 Vim 编辑器**

用 Rust 从零构建的终端 Vim 编辑器，基于 ratatui 渲染，提供 Vim 模式操作、Tree-sitter 语法高亮（11 种内置语言）、LSP 与格式化接入、PTY 终端缓冲、统一全局搜索（rg）与寄存器/剪贴板（OSC 52）等编辑器功能。面向 AI 工作流的部分：可将已知 agent CLI（claude、aider、codex 等）的 PTY 会话标记为 Agent 缓冲，通过左侧边栏统一管理，全局搜索可覆盖 agent 与终端回滚。默认零 LSP 后台进程，补全/重命名等为明确非目标。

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

- `:agent` 打开并自动识别已知 AI agent CLI 的 PTY 会话，`:Agents` 侧边栏统一管理
- Tree-sitter 语法高亮覆盖 11 种内置语言，支持运行时切换与语言覆盖
- 统一全局搜索覆盖项目文件、打开缓冲、agent 与终端回滚，支持正则/大小写切换
- 内建 `:perf` 实时性能遥测分屏（p50/p95/p99 延迟、慢帧计数）

## 适用场景

- 在终端里用 Vim 操作编辑代码并查看 Tree-sitter 高亮
- 在同一 TUI 中并行运行 claude/aider 等 agent CLI 并统一管理会话
- 跨项目文件、缓冲与 agent 输出做统一搜索定位

## 场景标签

 · 领域:开发工具/终端编辑器

## 证据(README 行号)

> L3: A scratch-built Rust Vim-native TUI for the AI era. `vix` leverages the native Ghostty/Kitty Keyboard Protocol, feat
> L231: |`:agent [cmd]`|Open a PTY session tagged as an AI Agent (known CLIs like `claude`, `agy`, `codex`, `aider`, `open
> L235: |`:Agents`|Toggle unified `Agents & Terminals` left-dock sidebar (`:Agent` / `:agents` aliases)|

## 星数曲线

```mermaid
xychart-beta
    title "danielnadar75/vix 星数(近 2 点)"
    x-axis ["2026-12-18", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-18 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `478916165ab4` · [字段定义](../../DATASET.md)*
