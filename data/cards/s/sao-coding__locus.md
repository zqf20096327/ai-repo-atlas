# sao-coding/locus

⭐ 399 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/sao-coding/locus) · 个人维护 · 中文 README

**Windows 下的 GPU 渲染数据库客户端，内置 MCP 服务器**

用 Rust 与 GPUI 编写的 Windows 数据库客户端，单个小体积 exe，GPU 渲染保持界面流畅。支持 MySQL/MariaDB、PostgreSQL、SQLite、Redis、Oracle、SQL Server 六种数据库连接，后两种经随附的 Go sidecar.exe 辅助进程接入。核心机制包括：查询执行时结果流式写入表格（慢查询不阻塞输入与切换）、Production 连接默认只读并配合定时解锁与审计日志、Spaces 工作区、命令面板、外键关系图、SSH 隧道、CSV/Excel 导入与多格式导出。内置可选 MCP 服务器（默认关闭，需 token）供 Claude Code、Cursor 等 AI 客户端读写数据库。提供安装包、便携 zip 与单文件 exe 三种分发形式，AGPL-3.0 许可。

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

- 流式结果网格：查询运行中数据持续流入，取消即停止服务端查询
- Production 连接默认只读，写入需定时解锁并记录审计日志
- 内置 MCP 服务器（127.0.0.1，默认关闭），供 Claude Code/Cursor 等 AI 客户端接入
- 支持 6 种数据库，Oracle/SQL Server 经随附 sidecar.exe 接入，无需额外安装

## 适用场景

- 在 Windows 上一站式管理 MySQL、PostgreSQL、Redis 等多种数据库连接
- 对生产库做受限读写操作并留下审计记录
- 让 Claude Code 等 AI 客户端通过 MCP 只读查询本地数据库
- 处理百万行大结果集并保持界面不卡顿

## 场景标签

 · 领域:数据库工具

## 证据(README 行号)

> L3:  A database client for Windows that stays smooth. GPU-rendered, written in Rust, one small exe.
> L114: **AI tools (MCP)**
> L115: - Built-in MCP server on `127.0.0.1` for Claude Code, Cursor and other clients (off by default,

## 星数曲线

```mermaid
xychart-beta
    title "sao-coding/locus 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 79 --> 428
    line [108, 137, 149, 172, 186, 203, 220, 228, 230, 264, 285, 297, 299, 304, 306, 314, 354, 368, 376, 381, 392, 393, 399]
```

2026-11-28 108 → 2026-12-24 399（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `92f116be9f3f` · [字段定义](../../DATASET.md)*
