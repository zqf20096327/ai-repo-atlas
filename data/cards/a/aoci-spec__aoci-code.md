# aoci-spec/aoci-code

⭐ 3,343 · Go · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**为编程 agent 提供代码库与数据库的持久化索引的本地 MCP 服务**

以 Go 编写的本地 MCP server + CLI，让编程 agent 在仓库内维护一份 Git 版本化的纯文本代码认知索引：模型逐文件撰写职责、依赖、公开契约与约束条目，agent 任务前一次性读取以掌握整个系统。MCP server 检测代码变更并发出需更新条目，agent 在任务完成时增量维护。支持 MySQL 5.7.6+/PostgreSQL 及带约束的 openGauss 6.0.5、SQLite 的表级索引；仅本地运行、只读、不联网、不存储数据库凭据。通过 GitHub Releases 的签名二进制包分发，源码构建需 Go 工具链。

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

- Git 版本化的纯文本全库索引（aoci.txt/aoci.code.txt 等文件），逐文件记录职责、关联、契约与不可推断约束
- MCP server 检测代码变更并下发条目更新，agent 增量维护索引
- 代码索引之外支持 MySQL/PostgreSQL/openGauss/SQLite 的表级数据库索引
- 本地运行：只读源码与表结构，不联网、不上传、凭据仅以环境变量名引用

## 适用场景

- 让 Claude Code/Codex/Cursor 等 agent 在大型代码库上开工前先建立系统级认知
- 接手他人或既有项目时快速交接开发上下文
- 为使用数据库的项目向 agent 同时提供代码与表结构知识
- 跨会话、跨成员、跨 agent 复用同一份项目理解而无需重建

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP se
> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L103: AOCI-CODE distills what actually matters for understanding and changing a system into a dense, plain-text index th

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2525 --> 3415
    line [2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335, 3341]
```

2026-11-20 2,599 → 2026-12-19 3,341（+742）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0a026f71b53e` · [字段定义](../../DATASET.md)*
