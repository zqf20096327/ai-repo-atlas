# apache/maka

⭐ 6,027 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/apache/maka)

**本地优先的终端与桌面 Agent 工作台，完整记录运行轨迹**

Apache Maka (Incubating) 是一个 local-first 的 agent 工作空间，提供终端与桌面两种外壳。核心是一个后台 Rust Runtime Host，负责模型执行、沙箱隔离、权限管理和 SQLite 状态存储，并以事件溯源方式记录每次运行、审批与工具回执，形成可审计的完整记录。由 NSH workbench UI 提供交互，支持插件内核、V8/Python 沙箱、Computer Use、ACP server 及容器化评估运行器。安装需 Rust、Node.js 24+、npm 与 just，从源码构建运行，macOS/Windows 有原生桌面形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 后台 Rust Host 统一管理模型执行、沙箱、权限与 SQLite 状态
- 事件溯源式审计记录：每次运行、审批与工具回执均有留存
- 终端与桌面共享同一 Host 进程，关窗后后台任务继续运行
- 提供插件 SDK、Computer Use 与容器化评估运行器

## 适用场景

- 在本地终端或桌面运行需要可审计轨迹的 agent 任务
- 为 Host 与 NSH UI 开发插件扩展能力
- 对 agent 在容器化环境中运行基准评估

## 场景标签

`GUI 自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Apache Maka (Incubating) is a local-first agent workspace for the terminal and desktop. A background Rust Runtime Ho
> L39: |plugins/|Agent runtime, workspace tools, skills, settings, interactions, and shared domain contracts|
> L40: |products/maka/|Product composition, NSH workbench, CLI, ACP server, and terminal/desktop shells|

## 星数曲线

```mermaid
xychart-beta
    title "apache/maka 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 5853 --> 6047
    line [5869, 5944, 5949, 5959, 5963, 5964, 5966, 5968, 5978, 5980, 5987, 5996, 5995, 5996, 5997, 6000, 6005, 6011, 6014, 6017, 6021, 6026, 6031, 6030, 6028, 6027]
```

2026-11-07 5,869 → 2026-12-07 6,027（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `79fa92aba119` · [字段定义](../../DATASET.md)*
