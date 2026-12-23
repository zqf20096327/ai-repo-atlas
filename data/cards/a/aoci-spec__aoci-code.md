# aoci-spec/aoci-code

⭐ 3,397 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**给编码 agent 提供 Git 版本化代码库长期索引的本地 MCP 服务器**

以 Go 编写的本地 MCP 服务器与 CLI，为代码库生成由模型撰写、每文件一行的纯文本索引（记录职责、关联文件、公共契约与不可违反约束），索引存于仓库内由 Git 版本化，供 Codex、Claude Code、Cursor、OpenCode 等 agent 在任务开始前一次性读取。MCP 服务器检测代码变更并发布需更新的条目，agent 在完成任务后增量维护。另支持对 MySQL、PostgreSQL、MongoDB、openGauss、SQLite 建表级数据库索引。本地只读运行，不联网、不存数据库凭据。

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

- 每文件一行的纯文本索引（F/R/A/S 字段与层级标签），存于仓库并随 Git 版本化
- MCP 服务器检测变更并发布更新条目，agent 完成任务后增量维护索引
- 支持 MySQL/PostgreSQL/MongoDB/openGauss/SQLite 的表级数据库索引
- 本地只读：不联网、不上传、数据库凭据仅以环境变量名引用

## 适用场景

- 让 agent 接手数十万行的既有代码库并继续开发
- 跨人员、跨 agent、跨会话保留对系统的理解
- agent 修改代码后自动保持索引与代码同步

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L20: **Build large systems without losing the plot.** In Codex, Claude Code, Cursor, OpenCode, and similar agents, your 
> L135: - A supported MCP host, such as Codex, Claude Code, Cursor, or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2854 --> 3446
    line [2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335, 3341, 3343, 3381, 3397]
```

2026-11-24 2,903 → 2026-12-23 3,397（+494）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9e7729d57ee7` · [字段定义](../../DATASET.md)*
