# niko0xdev/tablex

⭐ 4 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/niko0xdev/tablex) · 个人维护

**面向 macOS 用户的本地优先 SQL 客户端，内置 SQL 智能体工作流**

Rust 与 GPUI 构建的原生 macOS 数据库客户端：浏览表、编辑数据、对 PostgreSQL/MySQL/MariaDB/SQLite 执行 SQL，内置 Tree-sitter SQL 编辑器、查询历史、Record trace 键外键追踪与 CSV 导入导出。AI 部分为可选择的本地 Agent 工作流：调用用户安装的 Claude Code/Codex CLI 等 CLI，生成仅含 schema 上下文的 SQL 计划，写操作需人工审核。免费下载，源码 MIT 许可，无需注册账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Plan/Act 两模式的 Agent 工作流，写操作强制审核
- 凭据存于 macOS Keychain，本地优先存储
- 支持 SSH/SOCKS5 隧道与 Kubernetes port-forward 连接
- 提供 AWS RDS/SSM、GCP Cloud SQL、Azure 官方 CLI 连接辅助

## 适用场景

- 在 macOS 上浏览与编辑 PostgreSQL/MySQL/SQLite 数据
- 让 AI 智能体按审核流程生成并执行 SQL
- 经 SSH 隧道或云 CLI 辅助连接远程数据库
- 对生产库默认只读的保守查询场景

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A free, local-first database client for Mac, with an agent built into the SQL workflow.**
> L17: - **Built-in local agent workflow**: Plan and Act modes with Claude Code, Codex CLI, OpenCode, Gemini CLI, Pi, or G
> L67: TableX uses a supported agent CLI installed on your Mac. It can detect Claude Code, Codex CLI, OpenCode, Gemini CLI

## 星数曲线

```mermaid
xychart-beta
    title "niko0xdev/tablex 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a3dba1c2aced` · [字段定义](../../DATASET.md)*
