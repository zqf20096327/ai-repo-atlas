# DamienDrash/ferris-idea

⭐ 150 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DamienDrash/ferris-idea) · [官网](https://damiendrash.github.io/ferris-idea/) · 个人维护

**Rust 开源桌面 IDE：内置 SQL 客户端与面向 AI 编码代理的 MCP 服务器**

用 Rust 编写的桌面 IDE，将编辑器、代码洞察、重构、调试器、Git、数据库工具、HTTP 客户端和终端集成在单个原生窗口，支持 Python/JS/TS/Java/SQL 等语言与 PostgreSQL/MySQL/MariaDB/SQLite 数据库操作。其 IDE 操作同时暴露为 508 个 MCP 工具，AI 代理（如 Claude Code）可在用户授予的权限范围内调用重命名、断点、运行 SQL 等操作；变更类操作需显式授权并留本地日志。README 声明仅两种工作流达到稳定，窗口仅在 macOS Apple Silicon 上验证，代码主要由 AI 代理编写且未经外部安全审查。提供 brew/DMG/AppImage/Deb/ZIP/docker 等分发方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- IDE 操作暴露为 508 个 MCP 工具，代理经权限系统调用
- 21 项项目权限与 4 项数据库权限控制代理操作，变更留本地日志
- 内置 SQL 客户端：结果网格编辑、ER 图、查询计划、schema 对比生成迁移脚本
- 桌面窗口与浏览器试用版（无终端/调试器/代理的精简形态）双形态提供

## 适用场景

- 在单一窗口内完成代码编辑、调试、Git 与数据库查询
- 让 AI 编码代理通过 MCP 使用调试器、数据库会话和重构而非 shell
- 按 hunk 审查代理写入的代码并查看哪行由哪个代理编写
- 以开源方式获得 IntelliJ 式的代码与数据库工作流

## 场景标签

 · 领域:开发者工具/IDE 与数据库

## 证据(README 行号)

> L45: Ferris IDEA is a desktop IDE: editor, code insight, refactoring, debugger, Git, database tools, HTTP
> L48: The same operations are MCP tools. An agent such as Claude Code can
> L50: that changes something checks a right you grant.

## 星数曲线

```mermaid
xychart-beta
    title "DamienDrash/ferris-idea 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 164
    line [3, 5, 6, 7, 8, 9, 12, 14, 16, 17, 24, 26, 43, 95, 118, 137, 146, 150, 150]
```

2026-12-04 3 → 2027-01-02 150（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1e6cb81df040` · [字段定义](../../DATASET.md)*
