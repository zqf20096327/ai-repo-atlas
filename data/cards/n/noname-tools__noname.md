# noname-tools/noname

⭐ 6 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/noname-tools/noname) · 组织维护

**为 Claude Code 提供的 Rust 编写终端界面客户端**

noname 是用 Rust 与 ratatui 构建的 Claude Code 终端界面（TUI），替换 Claude Code 的界面而非引擎：`claude` 在底层运行，订阅、插件、技能、MCP 服务器与 hooks 保持可用。提供流式输出、内联权限确认、会话恢复、上下文/费用条、主题与动画背景、图片粘贴、后台任务，内置代码编辑器视图并支持语言服务器。支持 `--codex`、`--opencode`、`--agy` 切换其他引擎。跨 Linux/macOS/Windows，需已登录的 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 替换 Claude Code 界面而保留其引擎、订阅与插件生态
- 内置代码编辑器视图：文件树、语法高亮、vim 键位、语言服务器集成
- 多种安装途径：安装脚本、Homebrew、Scoop、cargo、Docker
- 可选 Codex/opencode/Antigravity 引擎

## 适用场景

- 在终端中以更丰富的界面使用 Claude Code 编程助手
- 用会话恢复与后台任务管理多个编码会话
- 在 kitty 等终端中自定义主题与动画背景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: noname is a terminal UI (TUI) for Claude Code, built in Rust with ratatui. It replaces the interface of Claude Code
> L26: - Linux, macOS and Windows; optional Codex engine with `--codex`, opencode engine with `--opencode` and Antigravity

## 星数曲线

```mermaid
xychart-beta
    title "noname-tools/noname 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-21"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-09 5 → 2026-12-21 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6ac05ecb29a8` · [字段定义](../../DATASET.md)*
