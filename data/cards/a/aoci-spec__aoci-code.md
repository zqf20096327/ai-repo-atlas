# aoci-spec/aoci-code

⭐ 3,191 · Go · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 个人维护 · 中文 README

**为编码 agent 提供持久化 Git 版本化代码库索引的本地 MCP 服务**

以 Go 编写的本地 CLI 与 MCP 服务器，让编码 agent 为整个代码库（可达约 50 万行）与数据库 schema 建立一行一文件的纯文本索引，随代码存于 Git 并可 diff、回滚。索引由模型撰写、MCP 服务器治理，代码变更后自动发出需更新的条目；agent 每次任务先读索引以减少重复检索。纯本地运行、只读源码与表结构、不联网、不存数据库凭据。当前版本 v0.2.0-rc10，采用 FSL-1.1-MIT 源码可得许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行一文件的代码索引（职责/关联/契约/约束 FRAS 字段），随项目存于 Git
- MCP 服务器检测代码变更并发出需更新的索引条目
- 支持 MySQL 5.7.6+/PostgreSQL 及带约束的 openGauss 6.0.5、SQLite 的表级索引
- 本地只读运行：不联网、不上传、凭据仅以环境变量名引用

## 适用场景

- 让 Claude Code/Codex/Cursor 等 agent 接手既有大型代码库时快速掌握全貌
- 项目更换开发者、更换 agent 或开启新会话时延续上下文
- 为代码与数据库表结构建立统一的 agent 可读索引

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L89: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and softw
> L91: AOCI-CODE distills what actually matters for understanding and changing a system into a dense, plain-text index tha
> L123: - A supported MCP host, such as Codex, Claude Code, Cursor, or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1585 --> 3337
    line [1815, 1826, 1731, 1879, 1893, 1899, 1904, 1912, 1917, 1922, 1929, 1934, 2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191]
```

2026-11-01 1,815 → 2026-12-04 3,191（+1,376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1be76112460e` · [字段定义](../../DATASET.md)*
