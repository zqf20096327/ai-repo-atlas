# locez/merry

⭐ 45 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/locez/merry) · 个人维护 · 中文 README

**终端编程 agent：Rust 单二进制运行时，CLI/TUI 与三语言 SDK**

基于统一 Rust 运行时的终端编程 agent：单一静态二进制无 JS 运行时与后台守护进程，核心统一管理会话、上下文编译、prompt 缓存、工具准入、OS 沙箱与生命周期，驱动交互式 TUI、无头 CI CLI、本地 Web 轨迹查看器及 Rust/Python/Swift SDK。默认沙箱隔离每条命令（Linux Landlock+seccomp、macOS Seatbelt，网络默认关闭），支持并行子 agent、MCP 服务器与 SKILL.md 技能。面向需要终端编程助手与自动化代码任务的开发者。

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

- 单一静态 Rust 二进制，TUI 空闲内存 26.8 MiB（自带基准测量）
- 默认沙箱：Linux Landlock+seccomp / macOS Seatbelt，网络默认关闭需批准
- 并行子 agent（explore/coder/review）与按角色 provider/model/budget 覆盖
- 原生 Rust/Python/Swift 6 SDK，含 iOS/macOS/visionOS XCFramework

## 适用场景

- 在终端里让 agent 修复失败的测试或执行编码任务
- 在 CI 中无头运行编程 agent（零磁盘 MERRY_* 配置）
- 在受沙箱约束的环境里运行有网络与文件系统隔离的 agent
- 通过 MCP 服务器与自定义角色扩展 agent 能力

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L28: What started as a personal terminal agent grew into a **runtime-first Rust architecture**: one core owns sessions, 
> L39:  Confines every command with Linux Landlock + seccomp or macOS Seatbelt (network closed unless approved); Windows u
> L47:  Multi-Provider &amp; Multi-Language

## 星数曲线

```mermaid
xychart-beta
    title "locez/merry 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 35 --> 46
    line [36, 37, 38, 39, 41, 43, 44, 45, 45]
```

2026-12-03 36 → 2026-12-23 45（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `18f6e7d7d126` · [字段定义](../../DATASET.md)*
