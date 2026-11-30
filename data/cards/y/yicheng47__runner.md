# yicheng47/runner

⭐ 586 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/yicheng47/runner) · [官网](https://runnersh.dev/) · 个人维护 · 中文 README

**让多个终端编码 Agent 在同一任务中协作的桌面编排器**

macOS/Windows 桌面应用（Linux beta），把 Claude Code、Codex、Antigravity CLI、pi 等 CLI 编码 Agent 组成可复用的 crew，在同一 mission 下各自保留真实 PTY 终端并通过共享 feed 协调；支持按槽位覆盖模型、`.crew.toml`/`.role.toml` 离线导入导出、任务向关联聊天回报、后台服务 runnerd 在应用关闭后保持会话、iPhone 远程查看（中继私有测试）。附 `runner` CLI 可启动聊天、crew 与跟随任务，支持 `--json`。会话与历史保存在本机。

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

- 以 crew/mission 组织多个 CLI 编码 Agent，每个 Agent 保留真实 PTY 终端
- `.crew.toml` 与 `.role.toml` 离线导入导出，支持 `--dry-run` 预检
- runnerd 后台服务使会话在应用关闭或崩溃后恢复
- 四款一级 Agent 官方维护适配，另有五款社区支持适配

## 适用场景

- 让 coder 与 reviewer 两个 Agent 在一个任务里接力完成编码与审查
- 在同一窗口集中管理 Claude Code/Codex 等多个编码 Agent 的会话
- 通过 iPhone 远程查看电脑上正在运行的 Agent 终端
- 用 CLI/脚本启动 crew 任务并让 Agent 驱动 Runner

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
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 352 --> 607
    line [405, 414, 418, 420, 423, 437, 373, 490, 504, 510, 514, 515, 518, 519, 521, 527, 537, 541, 543, 546, 548, 551, 561, 574, 580, 583, 586]
```

2026-10-28 405 → 2026-11-30 586（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `44b87eff9a58` · [字段定义](../../DATASET.md)*
