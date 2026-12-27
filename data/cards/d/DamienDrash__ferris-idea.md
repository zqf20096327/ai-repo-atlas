# DamienDrash/ferris-idea

⭐ 118 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/DamienDrash/ferris-idea) · [官网](https://damiendrash.github.io/ferris-idea/) · 个人维护

**Rust 原生开源 IDE：500+ 操作以 MCP 工具供 AI agent 调用**

用 Rust 编写的桌面 IDE，集成编辑器、代码洞察、重构、调试器、Git、数据库工具、HTTP 客户端与终端，对标 IntelliJ IDEA Ultimate 的功能范围（57 个功能区中 53 个完成并列核对）。核心机制是把 500+ IDE 操作暴露为类型化 MCP 工具，用户自带 agent（如 Claude Code 或 ACP agent）可在授权权限下操作 IDE；agent 操作受 21 项工作区权限与本地日志约束。仅验证 macOS Apple Silicon，Windows 尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 500+ IDE 操作以类型化 MCP 工具暴露，支持 stdio 或容器方式无窗口运行
- 21 项工作区权限与 4 项数据库连接权限控制 agent 操作，变更留本地日志
- 内置 SQL 客户端：SQL 控制台、ER 图、schema 比较、查询计划，13 种数据库连接器
- Apache-2.0，无账号、无许可检查

## 适用场景

- 在开源 IDE 中获得编辑、调试与数据库工具一体化体验
- 让 AI agent 通过 MCP 调用调试器、重构与 SQL 而非 shell
- PostgreSQL/MySQL 数据库开发与查询

## 场景标签

 · 领域:开发者工具/IDE

## 证据(README 行号)

> L44: Ferris IDEA is an open-source desktop IDE written in Rust: editor, code insight, refactoring,
> L47: has changed: it is also what we call an **IDE AI harness**. More than 500 of its operations are
> L49: through the IDE instead of through a shell. Every tool that changes something checks a right you

## 星数曲线

```mermaid
xychart-beta
    title "DamienDrash/ferris-idea 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 104
    line [3, 5, 6, 7, 8, 9, 12, 14, 16, 17, 24, 26, 43, 95]
```

2026-12-04 3 → 2026-12-27 95（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8fd61d17d3ab` · [字段定义](../../DATASET.md)*
