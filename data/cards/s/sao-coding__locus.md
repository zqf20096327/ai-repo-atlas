# sao-coding/locus

⭐ 404 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/sao-coding/locus) · 个人维护 · 中文 README

**Windows 上 GPU 渲染的流畅数据库客户端**

用 Rust 和 GPUI 编写的 Windows 数据库客户端，支持 MySQL/MariaDB、PostgreSQL、SQLite、Redis、Oracle、SQL Server。提供流式结果网格（查询运行时不阻塞输入和切换）、生产连接默认只读+定时解锁+审计日志、Spaces 多工作区、命令面板、SSH 隧道、CSV/Excel 导入与多种格式导出。提供安装包、便携版、单文件三种下载形式，需 Windows 10/11 64 位，AGPL-3.0 许可。内置可选 MCP 服务器（默认关闭）供 Claude Code、Cursor 等 AI 客户端连接。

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

- 流式结果网格：慢查询或大表不阻塞输入、滚动和切换标签，服务端可取消
- 生产连接默认只读，写入需定时解锁并记录审计日志
- 内置 MCP 服务器（默认关闭）供 Claude Code、Cursor 等客户端连接，按连接设 Off/Read-only/Read-write
- Spaces 多工作区、垂直标签、最多 4 分屏、SSH 隧道与 Windows Credential Manager 存密码

## 适用场景

- 在 Windows 上连接管理 MySQL、PostgreSQL、Redis 等多种数据库
- 对生产库做只读保护并审计写入操作
- 导入 CSV/Excel 并导出为多种格式
- 让 Claude Code/Cursor 等工具通过 MCP 查询数据库

## 场景标签

 · 领域:数据库工具/开发者工具

## 证据(README 行号)

> L3:  A database client for Windows that stays smooth. GPU-rendered, written in Rust, one small exe.
> L114: **AI tools (MCP)**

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `52ab1f5a35b0` · [字段定义](../../DATASET.md)*
