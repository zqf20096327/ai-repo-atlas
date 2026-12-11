# aoci-spec/aoci-code

⭐ 3,278 · Go · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**为编码 agent 提供持久化代码库索引的本地 MCP 服务器与 CLI**

用 Go 编写的本地 MCP 服务器与 CLI，让 Codex、Claude Code、Cursor、OpenCode 等编码 agent 在任务开始前读取一份 Git 版本化的代码库索引：模型为每个文件和数据库表各写一条 FRAS 条目（职责、关联读取、调用方依赖、不可违背约束），索引存于仓库内随 Git 版本化，MCP 服务器检测代码变更并提示 agent 增量更新。支持 MySQL/PostgreSQL/openGauss/SQLite 的表级数据库索引。本地只读运行，不联网、不存凭证。需源码编译或验证签名安装包。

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

- 每个文件一条 FRAS 索引条目，数百条覆盖整个系统供 agent 一次读取
- 索引存于仓库并由 Git 版本化，跨 agent、会话、维护者复用
- 支持 MySQL/PostgreSQL/openGauss/SQLite 的表级数据库索引
- 本地运行：只读代码与表结构、不联网上传、凭证仅引用环境变量名

## 适用场景

- 让编码 agent 接手数十万行的既有系统而无需逐次重读代码库
- 项目换人、换 agent 或新开会话时通过一次读取索引继续开发
- 为带数据库的系统同时提供代码与表结构上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L89: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and softw
> L20: **Build large systems without losing the plot.** In Codex, Claude Code, Cursor, OpenCode, and similar agents, your 
> L5: **A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP se

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1767 --> 3415
    line [1904, 1912, 1917, 1922, 1929, 1934, 2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3278]
```

2026-11-12 1,904 → 2026-12-11 3,278（+1,374）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e18f38c36cc4` · [字段定义](../../DATASET.md)*
