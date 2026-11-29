# aoci-spec/aoci-code

⭐ 3,103 · Go · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 个人维护

**为编码 agent 提供代码库与数据库的持久化 Git 版本索引**

Go 编写的本地 MCP server 与 CLI（aoci），在仓库内维护一组纯文本索引文件（aoci.txt/aoci.code.txt 等），由模型按每文件一行的 FRAS 格式撰写：职责、关联文件、公共契约与不可破坏的约束。Agent 在执行任务前先读索引获得系统全貌，MCP server 检测代码变更并派发待更新条目，索引随任务增量维护并随 Git 版本化。支持 MySQL 5.7.6+/PostgreSQL，以及 openGauss 6.0.5 与带约束的 SQLite 的表级索引。首次建索引约每 20 万行代码需一小时。仅本地运行、只读源码与表结构、不联网、不存储数据库凭据。当前版本 v0.2.0-rc6，FSL-1.1-MIT 许可。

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

- 每文件一行的 FRAS 索引条目：职责/关联/契约/约束
- 索引存于仓库内并由 Git 版本化，跨 agent/会话可复用
- MCP server 检测代码变更并派发条目更新，增量维护
- 支持 MySQL/PostgreSQL/openGauss/SQLite 的表级数据库索引

## 适用场景

- 让编码 agent 在任务开始前一次性了解整个代码库
- 接手大型存量系统时建立可维护的代码认知索引
- 团队/agent 交接或新会话时快速恢复上下文
- 同时索引代码与数据库表结构辅助开发

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP se
> L89: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and softw
> L126: AOCI-CODE integrates with the MCP host, not with a model-provider API. DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 1594 --> 3240
    line [1753, 1763, 1774, 1795, 1803, 1815, 1826, 1731, 1879, 1893, 1899, 1904, 1912, 1917, 1922, 1929, 1934, 2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103]
```

2026-10-27 1,753 → 2026-11-29 3,103（+1,350）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cd8c53f27ccb` · [字段定义](../../DATASET.md)*
