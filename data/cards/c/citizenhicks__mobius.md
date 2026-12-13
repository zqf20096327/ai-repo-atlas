# citizenhicks/mobius

⭐ 704 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/citizenhicks/mobius) · [官网](https://mobius.thinkingsand.dev) · 个人维护

**面向嵌入式 agent 的前端中立 Rust 运行时框架**

由多个 Rust crate 组成的嵌入式 agent 运行时：核心 mobius crate 提供 agent 循环、模型 provider 接入、沙箱、checkpoint 与中间件栈；配套自托管 gateway（管理工作区、Bot、会话与 provider 密钥）、终端 CLI 与原生 macOS 客户端。默认在 Seatbelt（macOS）/Bubblewrap（Linux）沙箱中执行 shell 命令。通过 crates.io 稳定版、nightly 候选版分发，支持 cargo 嵌入或 Homebrew/预编译包安装；README 还包含与 Codex CLI 在 Terminal-Bench 任务上的自测基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 前端中立的 Rust 核心库：AgentConfig/ModelRouter/沙箱/中间件可组合
- 自托管 gateway 支持多设备配对与持久会话、定时例程
- 默认沙箱执行 shell 命令（Seatbelt/Bubblewrap，不可用即失败）
- 支持 OpenAI Responses API 等多类 provider 接入

## 适用场景

- 在 Rust 项目中嵌入自定义 agent 运行时
- 在 Mac/Linux 自托管 gateway 管理本地 agent 会话
- 跨设备配对并保持任务在后台持续运行

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source runtime for embedded agents.
> L48:  Clients (macOS app and terminal CLI) stream live events to a self-hosted gateway on Mac or Linux, which runs the m
> L66: Build your own agent or frontend directly on the core `mobius` crate:

## 星数曲线

```mermaid
xychart-beta
    title "citizenhicks/mobius 星数(近 22 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13"]
    y-axis "stars" 531 --> 719
    line [546, 563, 594, 614, 624, 580, 607, 641, 640, 638, 632, 631, 629, 628, 626, 624, 622, 620, 619, 616, 704, 704]
```

2026-11-14 546 → 2026-12-13 704（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e56150aa7692` · [字段定义](../../DATASET.md)*
