# locez/merry

⭐ 46 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/locez/merry) · 个人维护 · 中文 README

**给终端开发者的轻量 Rust 编码 agent，带 CLI/TUI 与三语言 SDK**

以 Rust 运行时为核心构建的终端编码 agent：单一核心统一管理会话、上下文编译、prompt 缓存、工具准入、OS 沙箱与权限，驱动交互式 TUI、无头 CI 模式的 CLI、本地 Web 轨迹查看器，以及 Rust/Python/Swift 原生 SDK。使用需接入 LLM 提供商（OpenAI、Anthropic 或 ChatGPT 登录）。沙箱基于 Linux Landlock+seccomp、macOS Seatbelt，Windows 默认主机模式。安装以预编译二进制为主，源码编译需 Rust 1.95+。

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

- 统一 Rust 运行时驱动 TUI、无头 CI 与 Rust/Python/Swift 三套 SDK
- Linux Landlock+seccomp、macOS Seatbelt 沙箱隔离，网络默认关闭
- 递归子代理 /swarm 编排与 HTTP MCP、SKILL.md 支持
- 静态二进制约 26.8 MiB，无 Node 运行时或后台守护进程

## 适用场景

- 在终端中让 agent 执行修复测试、代码审查等编码任务
- CI 中以无头模式运行编码任务而不落盘
- 为 Rust/Python/Swift 项目集成编码 agent 能力

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L28: What started as a personal terminal agent grew into a **runtime-first Rust architecture**: one core owns sessions, 
> L42:  One static binary with no Node runtime or background daemon (benchmarks). Bring OpenAI, Anthropic, or your ChatGPT

## 星数曲线

```mermaid
xychart-beta
    title "locez/merry 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 35 --> 47
    line [36, 37, 38, 39, 41, 43, 44, 45, 46, 46]
```

2026-12-04 36 → 2027-01-02 46（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `aaf94ab9ae39` · [字段定义](../../DATASET.md)*
