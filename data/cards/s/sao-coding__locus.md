# sao-coding/locus

⭐ 299 · Rust · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/sao-coding/locus) · 个人维护 · 中文 README

**Windows 平台 GPU 渲染的数据库客户端**

用 Rust 与 GPUI 编写的 Windows 10/11 数据库客户端，单个小体积可执行文件、GPU 渲染。结果以流式方式写入表格，慢查询不阻塞输入与切页，可在服务端取消查询。内置 MySQL/MariaDB、PostgreSQL、SQLite、Redis 连接，Oracle 与 SQL Server 通过随附的 sidecar.exe 辅助程序连接。提供 Production 连接写保护（只读默认、定时解锁、审计日志）、Spaces 工作区、关系图、命令面板、SSH 隧道，密码存于 Windows Credential Manager。提供安装包、便携 zip、单文件版三种分发形式，另可从源码构建。可选内置 MCP 服务器（默认关闭）供 Claude Code、Cursor 等客户端连接。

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

- 流式结果网格：查询运行中即显示行，服务端取消
- Production 连接写保护：只读默认、定时解锁、逐条确认与审计日志
- 内置 MySQL/MariaDB、PostgreSQL、SQLite、Redis，Oracle/SQL Server 经捆绑 sidecar 连接
- 内置 MCP 服务器（127.0.0.1，默认关闭）供 Claude Code、Cursor 等客户端接入

## 适用场景

- 在 Windows 上日常管理 MySQL、PostgreSQL、Redis 等数据库
- 对生产库执行查询时需要写入保护与审计记录
- 导入导出 CSV/Excel/JSON 等格式的数据
- 让 Claude Code、Cursor 等 AI 客户端通过 MCP 读取数据库

## 场景标签

 · 领域:数据库工具/开发者工具

## 证据(README 行号)

> L3:  A database client for Windows that stays smooth. GPU-rendered, written in Rust, one small exe.
> L115: - Built-in MCP server on `127.0.0.1` for Claude Code, Cursor and other clients (off by default,

## 星数曲线

```mermaid
xychart-beta
    title "sao-coding/locus 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 89 --> 318
    line [108, 137, 149, 172, 186, 203, 220, 228, 230, 264, 285, 297, 299]
```

2026-11-28 108 → 2026-12-13 299（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2fc84cf1972a` · [字段定义](../../DATASET.md)*
