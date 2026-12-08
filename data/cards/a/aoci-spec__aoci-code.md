# aoci-spec/aoci-code

⭐ 3,252 · Go · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**给编码代理提供代码库与数据库索引的本地 MCP 服务**

用 Go 编写的本地 MCP 服务器与 CLI，为代码库维护一份随 Git 版本化的纯文本索引：由模型逐文件撰写条目，记录职责、关联、公共契约与不可破坏的约束，代理先读索引再开始任务，减少每次重复搜索与重读。索引存于仓库内，变更后由 MCP 检测并驱动代理增量更新；另可为 MySQL/PostgreSQL（及 openGauss/SQLite）生成表级索引。本地运行、只读、不联网、不存凭证。当前版本 v0.2.0-rc13，采用 FSL-1.1-MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐文件纯文本索引，Git 版本化，跨代理、跨会话可复用
- MCP 服务器检测代码变更并驱动代理增量维护索引
- 支持 MySQL/PostgreSQL/openGauss/SQLite 的表级数据库索引
- 本地运行：只读源码与表结构，不联网、不存储数据库凭证

## 适用场景

- 让编码代理接手现有大型代码库而不必反复重读
- 更换代理、换人或新开会话时通过读索引快速恢复上下文
- 非专业开发者持续迭代自己的系统
- 让代理同时理解代码与数据库结构

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L89: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and softw
> L91: AOCI-CODE distills what actually matters for understanding and changing a system into a dense, plain-text index tha
> L123: - A supported MCP host, such as Codex, Claude Code, Cursor, or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1744 --> 3367
    line [1879, 1893, 1899, 1904, 1912, 1917, 1922, 1929, 1934, 2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3232]
```

2026-11-08 1,879 → 2026-12-08 3,232（+1,353）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `28a817ce7635` · [字段定义](../../DATASET.md)*
