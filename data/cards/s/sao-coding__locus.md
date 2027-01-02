# sao-coding/locus

⭐ 421 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/sao-coding/locus) · 个人维护 · 中文 README

**面向 Windows/Linux 的 GPU 渲染数据库客户端**

用 Rust 与 GPUI 编写的桌面数据库客户端：查询结果流式加载不阻塞 UI，生产连接默认只读、写入需定时解锁并逐条确认，写入记录本地审计日志。支持 MySQL/MariaDB、PostgreSQL、SQLite、Redis、Oracle、SQL Server，无需额外驱动。提供 Spaces 分组、四分屏、命令面板、外键关系图、CSV/Excel 导入与多种格式导出、SSH 隧道。内置默认关闭、绑定 127.0.0.1 的本地 MCP 服务器供 Claude Code、Cursor 等 AI 客户端访问。无遥测、无账号。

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

- 流式结果网格，服务端取消查询，UI 不阻塞
- 生产连接默认只读，写入需解锁并逐条确认，留本地审计日志
- 内置 Rust 原生驱动，Oracle/SQL Server 通过打包 sidecar 连接
- 内置本地 MCP 服务器（默认关闭）供 Claude Code、Cursor 等 AI 客户端使用

## 适用场景

- 在 Windows/Linux 上管理 MySQL、PostgreSQL、SQLite、Redis、Oracle 等数据库连接
- 需要防止误写生产库的日常查询与运维操作
- 大数据量结果集的浏览、筛选与导出
- 让 Claude Code、Cursor 等客户端通过 MCP 访问本地数据库连接

## 场景标签

 · 领域:数据库工具/开发者工具

## 证据(README 行号)

> L3:  A GPU-rendered database client that stays smooth under load.
> L91:  Built-in local MCP server (<code>127.0.0.1</code>, off by default, token-protected) for Claude Code, Cursor, and o

## 星数曲线

```mermaid
xychart-beta
    title "sao-coding/locus 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 182 --> 438
    line [203, 220, 228, 230, 264, 285, 297, 299, 304, 306, 314, 354, 368, 376, 381, 392, 393, 399, 404, 408, 409, 410, 414, 415, 417, 417]
```

2026-12-04 203 → 2027-01-02 417（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3dd7eabf8d51` · [字段定义](../../DATASET.md)*
