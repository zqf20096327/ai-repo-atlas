# locez/merry

⭐ 43 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/locez/merry) · 个人维护 · 中文 README

**面向开发者的轻量终端编码 agent，Rust 单运行时**

以统一 Rust 运行时为核心的终端编码 agent：一个核心管理会话、上下文编译、提示缓存、工具准入、OS 沙箱与权限，驱动交互式 TUI、无头 CI CLI、本地 Web 轨迹查看器，并提供 Rust/Python/Swift SDK。默认沙箱隔离（Linux Landlock+seccomp、macOS Seatbelt），支持并行子 agent、MCP 服务器与 SKILL.md 技能。预编译二进制安装无需 Rust 或 Node.js。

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

- 单静态 Rust 二进制，TUI 空闲内存 23.4 MiB（自带基准表）
- 默认沙箱：Linux Landlock+seccomp / macOS Seatbelt，网络默认关闭需批准
- 内置 explore/coder/review 子 agent，支持 Git worktree 隔离与按角色模型覆盖
- 原生 Rust、Python、Swift 6 SDK，含 iOS/macOS/visionOS XCFramework

## 适用场景

- 在仓库里用 TUI 进行多轮编码会话并审查 AI 修改
- 在 CI 中用无头命令执行修复测试等编码任务
- 需要默认沙箱隔离命令执行的受限环境编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Merry — Lightweight terminal coding agent powered by a unified Rust runtime
> L28: What started as a personal terminal agent grew into a **runtime-first Rust architecture**: one core owns sessions, 
> L48:  OpenAI Responses &amp; Chat Completions, Anthropic Messages, per-role model overrides, zero-disk <code>MERRY_*</co

## 星数曲线

```mermaid
xychart-beta
    title "locez/merry 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 35 --> 44
    line [36, 37, 38, 39, 41, 43, 43]
```

2026-12-03 36 → 2026-12-17 43（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `bace243faa04` · [字段定义](../../DATASET.md)*
