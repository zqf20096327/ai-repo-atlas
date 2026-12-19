# locez/merry

⭐ 45 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/locez/merry) · 个人维护 · 中文 README

**给开发者的轻量终端编码 agent，统一 Rust 运行时**

以统一 Rust 运行时为核心的终端编码 agent：一个核心承担会话、上下文编译、prompt 缓存、工具准入、OS 沙箱、权限与生命周期，驱动交互式 TUI、无头 CI CLI、本地 Web 轨迹查看器及 Rust/Python/Swift 6 SDK。内置 Landlock+seccomp/Seatbelt 沙箱、三态能力策略、并行子代理与 Git worktree 隔离、MCP 服务器接入与 SKILL.md 技能。提供预编译二进制、cargo install、Nix 等安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一静态 Rust 二进制，无 JS 运行时与后台守护进程
- Linux Landlock+seccomp / macOS Seatbelt 默认沙箱与三态权限策略
- 并行子代理（explore/coder/review）与 Git worktree 隔离
- 原生 Rust、Python、Swift 6 SDK，含 Apple XCFramework 嵌入

## 适用场景

- 在终端里让 AI 代理完成修复测试、代码审查等编码任务
- 在 CI 中无头运行编码代理（零磁盘 MERRY_* 配置）
- 通过 MCP 服务器与自定义 SKILL.md 扩展代理能力
- 在受限环境下以沙箱方式安全执行模型生成的命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Merry — Lightweight terminal coding agent powered by a unified Rust runtime
> L28: What started as a personal terminal agent grew into a **runtime-first Rust architecture**: one core owns sessions, 
> L39:  Confines every command with Linux Landlock + seccomp or macOS Seatbelt (network closed unless approved); Windows u

## 星数曲线

```mermaid
xychart-beta
    title "locez/merry 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 45
    line [36, 37, 38, 39, 41, 43, 44, 44]
```

2026-12-03 36 → 2026-12-19 44（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1ed1c6b2c298` · [字段定义](../../DATASET.md)*
