# aoci-spec/aoci-code

⭐ 3,418 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**给编码 Agent 提供持久化、Git 版本管理的代码库与数据库索引**

用 Go 实现的本地 MCP 服务器与 CLI，为 Codex、Claude Code、Cursor、OpenCode 等编码 Agent 维护一份每文件一行的纯文本代码索引与数据库表结构索引。索引存于项目仓库内，由 Git 版本管理；MCP 服务器检测代码变更并提示 Agent 更新条目。支持 MySQL、PostgreSQL、MongoDB、openGauss、SQLite 数据库索引。本地只读运行，不联网、不存储数据库凭据。首次索引约每小时处理 20 万行代码。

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

- 每文件一行的 FRAS 索引格式：职责、关联阅读、调用契约、隐含约束
- 索引存于仓库内并由 Git 版本管理，跨任务、跨会话、跨 Agent 复用
- 支持代码索引与数据库表级索引（MySQL/PostgreSQL/MongoDB/openGauss/SQLite）
- 本地运行：只读代码与表结构，不联网上传、不存储凭据

## 适用场景

- 让编码 Agent 在接手大型既有代码库时先建立系统级认知
- 项目换人、换 Agent 或开新会话时从索引恢复上下文
- 让 Agent 同时理解代码与数据库结构后再开发

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L103: AOCI-CODE distills what actually matters for understanding and changing a system into a dense, plain-text index th
> L20: **Build large systems without losing the plot.** In Codex, Claude Code, Cursor, OpenCode, and similar agents, your 

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3028 --> 3453
    line [3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335, 3341, 3343, 3381, 3397, 3406, 3412, 3418]
```

2026-11-27 3,063 → 2026-12-26 3,418（+355）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2fa588a2a663` · [字段定义](../../DATASET.md)*
