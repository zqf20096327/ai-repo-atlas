# sao-coding/locus

⭐ 414 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/sao-coding/locus) · 个人维护 · 中文 README

**面向开发者的 Windows GPU 渲染数据库客户端**

用 Rust 与 GPUI 编写的 Windows 数据库客户端，内置 MySQL/MariaDB、PostgreSQL、SQLite、Redis 连接，Oracle 与 SQL Server 通过随附的 sidecar 辅助程序连接。提供流式结果网格、生产连接默认只读加定时解锁与审计日志、Spaces 多工作区、命令面板、关系图、SSH 隧道、CSV/Excel 导入与多种格式导出。安装包、便携 zip、单文件 exe 与 Linux AppImage 从 Releases 获取；另提供源码构建路径（需 Rust 与 Go）。可选内置 MCP server（默认关闭）供 Claude Code、Cursor 等客户端接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式结果网格，查询运行期间不阻塞输入与切页，服务端取消
- 生产连接默认只读，写入需定时解锁并记录审计日志
- 内置 MCP server（127.0.0.1，默认关闭，需 token），支持按连接设置只读/读写
- 支持 MySQL、PostgreSQL、SQLite、Redis 内置连接，Oracle/SQL Server 经 sidecar 连接

## 适用场景

- 在 Windows 上集中管理 MySQL、PostgreSQL、Redis 等多种数据库连接
- 查询生产库时防止误写入，所有写操作留审计记录
- 通过 MCP 让 Claude Code 或 Cursor 读取数据库上下文
- 流式浏览百万行大表并随时中止查询

## 场景标签

 · 领域:数据库工具/开发工具

## 证据(README 行号)

> L3:  A database client for Windows that stays smooth. GPU-rendered, written in Rust, one small exe.
> L121: **AI tools (MCP)**
> L122: - Built-in MCP server on `127.0.0.1` for Claude Code, Cursor and other clients (off by default,

## 星数曲线

```mermaid
xychart-beta
    title "sao-coding/locus 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 123 --> 440
    line [149, 172, 186, 203, 220, 228, 230, 264, 285, 297, 299, 304, 306, 314, 354, 368, 376, 381, 392, 393, 399, 404, 408, 409, 410, 414]
```

2026-12-01 149 → 2026-12-30 414（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e7b108cda17a` · [字段定义](../../DATASET.md)*
