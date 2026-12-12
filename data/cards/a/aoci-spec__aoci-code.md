# aoci-spec/aoci-code

⭐ 3,315 · Go · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**为编码 Agent 提供 Git 版本化的代码库与数据库索引（MCP 服务）**

以 Go 编写的本地 MCP 服务器与 CLI，让编码代理在仓库内维护一份持久化、Git 版本化的纯文本索引：每个文件和数据库表一条条目，记录职责、关联、公共契约与兼容约束。代理在任务前先读索引以获得全系统上下文，MCP 服务器检测代码变更并提示需更新的条目。支持 PostgreSQL、MySQL、openGauss 6.0.5 与 SQLite 的表级索引；仅本地运行、不联网、凭据经环境变量引用而不存储。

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

- 每文件一条的 FRAS 条目格式：职责、需联读文件、调用方依赖、不可从代码推断的约束
- 索引随仓库走、由 Git 版本化，可在人员/代理/会话切换时复用
- MCP 服务器检测变更并驱动增量维护，无需人工重写索引
- 支持 MySQL、PostgreSQL、openGauss 6.0.5 与 SQLite 的表级数据库索引

## 适用场景

- 让代理在 50 万行级既有代码库上接手开发前先建立索引
- 多会话或多代理协作时避免反复重读仓库
- 为代理同时提供代码与数据库表结构的联合上下文
- 非专业开发者在代理辅助下持续迭代自己的系统

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Build large systems without losing the plot.** In Codex, Claude Code, Cursor, OpenCode, and similar agents, your 
> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L103: AOCI-CODE distills what actually matters for understanding and changing a system into a dense, plain-text index th

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1774 --> 3439
    line [1912, 1917, 1922, 1929, 1934, 2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301]
```

2026-11-13 1,912 → 2026-12-12 3,301（+1,389）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `33791e894d37` · [字段定义](../../DATASET.md)*
