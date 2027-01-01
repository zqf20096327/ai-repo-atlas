# DamienDrash/ferris-idea

⭐ 150 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DamienDrash/ferris-idea) · [官网](https://damiendrash.github.io/ferris-idea/) · 个人维护

**Rust 原生开源 IDE：内置 SQL 客户端与 MCP 服务器供 AI agent 使用**

桌面 IDE，将编辑器、代码洞察、重构、调试器、Git、SQL 客户端（PostgreSQL/MySQL/MariaDB/SQLite）、HTTP 客户端与终端集成在一个原生窗口。其核心操作同时暴露为 508 个 MCP 工具，连接的 AI agent（如 Claude Code）可在授权范围内调用重命名、断点、运行 SQL 等操作；权限按项目与数据库分级（21+4 项），所有变更写入本地日志。稳定范围仅限两类工作流，窗口仅在 macOS Apple Silicon 上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编辑器、调试器、Git、SQL 客户端、HTTP 客户端与终端集于一个 Rust 原生窗口
- 同一操作暴露为 508 个 MCP 工具，agent 在用户授权下调用
- 21 项项目权限 + 4 项数据库权限，变更操作留本地日志
- 提供浏览器试用版与连接手机/平板的实验性应用

## 适用场景

- 在 macOS 上以 IntelliJ 风格一体管理代码与数据库
- 让 AI agent 使用调试器、数据库会话与重构而非 shell
- 审阅 agent 逐 hunk 写入的代码
- 用 SQL 控制台、ER 图与查询计划处理数据

## 场景标签

 · 领域:开发者工具/IDE

## 证据(README 行号)

> L5:  An open-source IDE written in Rust, with a built-in SQL client.
> L48: The same operations are MCP tools. An agent such as Claude Code can
> L45: Ferris IDEA is a desktop IDE: editor, code insight, refactoring, debugger, Git, database tools, HTTP

## 星数曲线

```mermaid
xychart-beta
    title "DamienDrash/ferris-idea 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 164
    line [3, 5, 6, 7, 8, 9, 12, 14, 16, 17, 24, 26, 43, 95, 118, 137, 146, 150]
```

2026-12-04 3 → 2027-01-01 150（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a8b3c5ff8cfa` · [字段定义](../../DATASET.md)*
