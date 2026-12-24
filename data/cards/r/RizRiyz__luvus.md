# RizRiyz/luvus

⭐ 1,039 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/RizRiyz/luvus) · [官网](https://luvus.dev) · 个人维护 · 中文 README

**AI 编码 agent 的终端任务控制台：统一运行与监控**

一个以 Rust 编写（crates.io 发布）、面向终端的多路复用器，把多个 AI 编码 agent 与 shell 并排运行在同一终端中。核心机制包括：无需插件即可自动检测支持的 agent 并在 AGENTS 侧栏显示状态、token、成本与上下文占用；后台服务器使会话在关闭终端或重启后保留并恢复 agent 对话；提供 Git 感知文件树、DIFF 审阅、可向运行中 agent 发送反馈；支持 worktree 编排、任务队列与 UHP 协议。提供 curl 脚本、PowerShell、.deb/.rpm 安装方式，支持 9 种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测支持的 agent，侧栏实时显示 working/blocked/done/idle 状态与 token、成本
- 后台服务器支持 detach/重启后恢复布局与 agent 会话
- Git 感知文件树与 DIFF 审阅，可将审阅意见发送给运行中的 agent
- worktree 编排、依赖任务队列、质量门与 UHP 1.0 协议

## 适用场景

- 在同一终端并行运行多个 AI 编码 agent 并统一监控状态
- 关闭终端或重启后恢复 agent 会话继续工作
- 在不离开终端的情况下审阅 agent 的代码改动并反馈
- 用任务队列与 worktree 协调多个 agent 的依赖任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Mission control for your AI coding agents.**
> L146: |Agent|Live status|Session resume|Precise events (hook)|

## 星数曲线

```mermaid
xychart-beta
    title "RizRiyz/luvus 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1015 --> 1041
    line [1017, 1019, 1020, 1021, 1022, 1024, 1025, 1024, 1025, 1026, 1030, 1033, 1036, 1038, 1037, 1038, 1039]
```

2026-11-25 1,017 → 2026-12-24 1,039（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bb90d145033e` · [字段定义](../../DATASET.md)*
