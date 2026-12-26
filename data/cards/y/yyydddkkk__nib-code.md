# yyydddkkk/nib-code

⭐ 32 · Zig · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yyydddkkk/nib-code) · 个人维护 · 中文 README

**单二进制终端编码 agent：在 CLI/TUI 中执行代码修改任务**

以 Zig 编写、内嵌 JavaScript 引擎的静态二进制编码 agent，提供持久会话与 TUI 界面，不依赖 Node.js 或 Python 运行时，无常驻守护进程。模型通过 `/provider` 登录、`/model` 选择，支持自定义 endpoint。核心机制是模型编写 JavaScript 组合工具，在单个 Step 内完成读取、编辑与验证，可并发执行。扩展（Skills/插件/MCP/hooks）默认 opt-in；提供工作区写沙箱、本地会话日志、无遥测。Windows 为预览版，Linux x86_64/arm64 与 macOS Apple silicon 提供安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个静态二进制，4–9 MiB 量级，无 Node.js/Python 运行时依赖
- JavaScript Runs：模型编写脚本组合工具，一步内读写验证并并发执行
- 多 provider 接入：Codex、Claude、OpenAI、DeepSeek、Grok 及自定义 endpoint
- 本地会话日志、可选工作区写沙箱、无遥测与后台更新检查

## 适用场景

- 在终端中让 agent 修复代码并通过真实 diff 检查改动
- 在项目目录里以 TUI 交互式对话并恢复上次会话
- 用 `/btw` 在任务运行中穿插提无工具的问题
- 以后台子 agent 在独立 Git worktree 中并行执行任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A coding agent without compromise.
> L9: One static binary, with a complete toolchain, persistent sessions, and a terminal interface. Written in Zig, with an
> L30: Use `/provider` to sign in and `/model` to choose a model. Codex, Claude, OpenAI, DeepSeek, Grok, or your own endpo

## 星数曲线

```mermaid
xychart-beta
    title "yyydddkkk/nib-code 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 34
    line [5, 15, 19, 25, 26, 25, 31, 27, 31, 32, 32]
```

2026-11-27 5 → 2026-12-26 32（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `54a4cd9a075d` · [字段定义](../../DATASET.md)*
