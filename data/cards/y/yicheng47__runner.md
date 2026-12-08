# yicheng47/runner

⭐ 600 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**让多个终端编码 agent 在同一任务中协同的桌面编排器**

面向使用 CLI 编码 agent 的开发者：把 Claude Code、Codex、Antigravity CLI、pi 等 agent 组成可复用的 crew，在真实 PTY 终端中并行运行同一任务，通过共享 mission feed 协调并向用户提问。支持任务单槽位独立停止/恢复、任务汇报回聊天、iOS 远程查看与应答（中继私有测试）、MCP/skills 统一管理、后台服务 runnerd 保持会话。提供 runner CLI 与 .crew.toml/.role.toml 导入导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一等支持的 4 个 agent 运行时：Claude Code、Codex、Antigravity CLI、pi
- 真实 PTY 终端，每个 agent 保留自己的 TUI（基于 libghostty-vt）
- runner CLI 可启动聊天与任务并支持 --json，附带供 agent 调用的 skill
- 后台服务 runnerd 使 agent 会话在关闭应用后仍保持

## 适用场景

- 让 coder 与 reviewer 两个 agent 角色协同完成编码与审查
- 在一台机器上同时管理多个终端 agent 会话
- 通过 iPhone 远程查看和应答电脑上的 agent 任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Claude Code, Codex, Antigravity CLI and pi on the same task, in one mission. Each agent keeps its own TUI in a rea
> L43: Runner brings CLI coding agents together in reusable crews, with real terminals and a shared mission feed. Your ses
> L92: **First-tier:** Claude Code, Codex, Antigravity CLI and pi. These four runtimes are Runner's first-class citizens —

## 星数曲线

```mermaid
xychart-beta
    title "yicheng47/runner 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 479 --> 612
    line [490, 504, 510, 514, 515, 518, 519, 521, 527, 537, 541, 543, 546, 548, 551, 561, 574, 580, 583, 586, 591, 592, 596, 600, 601, 600, 600]
```

2026-11-08 490 → 2026-12-08 600（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `30c6504ba869` · [字段定义](../../DATASET.md)*
