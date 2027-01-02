# rmpaolillo/DbCraft

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rmpaolillo/DbCraft) · 个人维护

**面向开发者的 Rust 原生多数据库桌面客户端，内置 AI 助手**

用 Rust 与 egui 编写的跨平台数据库 GUI：连接管理（SSL/TLS、SSH/HTTP 隧道、系统钥匙串存密码）、对象树、虚拟化数据表格、SQL 编辑器（补全、Explain、格式化）、可视化查询构建器、表设计器、ER 图、备份恢复、定时任务、CSV/JSON/Excel 导入导出。内置 AI 助手可读取库结构与数据、生成并解释 SQL，改动须经用户确认后执行；支持本地模型（LM Studio、Ollama）或 OpenAI 兼容云服务，按顺序回退。提供 macOS/Windows/Linux 安装包，亦可从源码构建。当前为 v0.2 早期开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 MySQL/MariaDB、PostgreSQL、SQL Server、SQLite 四类引擎
- AI 助手具备数据库工具（读结构、只读查询、确认后执行变更）
- 本地模型（LM Studio/Ollama）路径下数据不出本机
- 内置 SSH/HTTP 隧道与系统钥匙串密钥管理

## 适用场景

- 用一个桌面客户端管理多种数据库连接
- 让 AI 助手生成并解释 SQL 后在编辑器中打开
- 图形化设计表结构、查看 ER 图与执行备份

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: **A fast, native, open-source desktop database client written in Rust.**
> L15: It also has a built-in **AI assistant**: ask in plain language and it reads the structure and data of your database
> L45: |**AI chat**|An AI assistant in a panel on the right (**Chat AI** in the toolbar), the same as OpenSlate's: it writ

## 星数曲线

```mermaid
xychart-beta
    title "rmpaolillo/DbCraft 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `9d5da82ca21f` · [字段定义](../../DATASET.md)*
