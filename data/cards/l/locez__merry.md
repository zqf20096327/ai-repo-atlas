# locez/merry

⭐ 46 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/locez/merry) · 个人维护 · 中文 README

**终端编码 agent：单 Rust 运行时驱动 TUI/CLI 与多语言 SDK**

以 Rust 运行时为核心的终端编码 agent：一个内核统一管理会话、上下文编译、提示缓存、工具准入、OS 沙箱与权限生命周期，驱动交互式 TUI、无头 CI CLI、本地 Web 轨迹查看器及 Rust/Python/Swift 6 原生 SDK。沙箱层在 Linux 用 Landlock+seccomp、macOS 用 Seatbelt 隔离命令执行，默认断网并隔离 API key；支持 /swarm 分形子代理编排、SKILL.md 技能与 HTTP MCP。预编译二进制约 26.8 MiB，无需 Node 运行时。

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

- 单一 Rust 内核统一沙箱、权限、重试与压缩策略，TUI/CI/SDK 零策略重复
- Linux Landlock+seccomp 与 macOS Seatbelt 默认沙箱隔离，凭据进程外存放
- /swarm 分形子代理编排，子代理可递归派生并出具确定性回执
- Rust/Python/Swift 6 原生 SDK 与静态二进制分发

## 适用场景

- 在终端里以交互式 TUI 进行长会话编码与代码审查
- 在 CI 中以无头模式运行编码任务
- 通过 MCP 与 SKILL.md 扩展 agent 能力
- 以 SDK 形式在 Rust/Python/Swift 项目中嵌入编码代理

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Merry — Lightweight terminal coding agent powered by a unified Rust runtime
> L28: What started as a personal terminal agent grew into a **runtime-first Rust architecture**: one core owns sessions, 
> L36:  Stop choosing between endless approval prompts and <code>--dangerously-skip-permissions</code>. Linux Landlock + s

## 星数曲线

```mermaid
xychart-beta
    title "locez/merry 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 35 --> 47
    line [36, 37, 38, 39, 41, 43, 44, 45, 46, 46]
```

2026-12-03 36 → 2026-12-31 46（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9ea4a6e3984c` · [字段定义](../../DATASET.md)*
