# locez/merry

⭐ 37 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/locez/merry) · 个人维护 · 中文 README

**轻量级终端编码 Agent：单 Rust 二进制驱动 CLI/TUI 与多语言 SDK**

用统一 Rust 运行时实现会话管理、工具准入、上下文压缩、权限与生命周期的终端编码 Agent，同一核心服务 TUI、headless CLI、Rust crate 与 Python SDK。提供流式 Markdown/diff 输出、Plan Mode、并行子 Agent（explore/coder/review + 自定义角色）、Git worktree 隔离、SKILL.md 技能、持久记忆、HTTP MCP 服务器与可恢复会话。沙箱默认启用（Linux Landlock+seccomp、macOS Seatbelt），凭据经环境变量隔离防止泄漏。Swift API 见主题标签，README 正文未展开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单原生 Rust 二进制，无 JS 运行时与后台守护进程，空闲内存约 23 MiB
- 并行子 Agent 角色与 Git worktree 隔离，Tasks 面板实时监控
- 默认沙箱：Linux Landlock+seccomp / macOS Seatbelt，MERRY_* 环境变量隔离
- Rust/Python SDK，支持 #[merry::tool] 声明式工具与 HookRegistry 生命周期钩子

## 适用场景

- 在终端里让 Agent 修复失败的测试或执行编码任务
- CI 中用 MERRY_* 环境变量零磁盘配置运行 headless 编码
- 以 SDK 形式在 Rust/Python 项目中嵌入 Agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A lightweight terminal coding agent powered by a unified Rust runtime.**
> L25: One Rust runtime owns sessions, tool admission, context compilation, permissions, and lifecycle — serving the termi
> L30: - **Sandboxed by Default** — Confines every process action via Linux Landlock + seccomp or macOS Seatbelt with work

## 星数曲线

```mermaid
xychart-beta
    title "locez/merry 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-12-03 36 → 2026-12-06 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5057968b7c67` · [字段定义](../../DATASET.md)*
