# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**AI agent 的个人记忆与知识库：自托管 PostgreSQL 上的 OKF Markdown，经 MCP 读写**

capa 面向单人或小团队及其 agent，把知识存为带 YAML frontmatter 的 OKF Markdown 概念，全部落在用户自托管的一个 PostgreSQL 数据库中（含向量与词索引），通过 MCP（Streamable HTTP 或 stdio）向 agent 提供按语义与按词检索、整概念读取、带版本检查的写入。检索环节仅一次 embeddings 调用加排序，无 LLM 参与抽取；提供 62 条规则的 linter、写入审计 feed 与结果字节预算。支持 Obsidian 式目录 bundle 的导入与逐字节导出，配套 capsa-setup/resume/checkpoint/curate 技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识以 OKF Markdown 概念存储，import/export 逐字节往返
- 检索无模型参与：一次 embeddings 调用加排序，BM25 词检索开箱即用
- 通过 MCP 服务（HTTP /mcp 与 stdio），带写入审计与结果大小预算
- 多种安装途径：安装脚本、Docker Compose、go install、deb/rpm/apk 包

## 适用场景

- 让 coding assistant 跨会话记住项目决策并可溯源
- 把现有 Obsidian/Markdown 目录整体导入为 agent 可检索的知识库
- 自托管场景下为个人或小团队的 agent 提供统一记忆存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL database you run yourself: not
> L29: - **One binary, one database.** OKF Markdown bundles live in one PostgreSQL database — the concepts, the vectors an
> L32: An agent's first steps are in the skills under `skills/`. `capsa-setup` installs capsa. `capsa-resume` says where t

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 45, 46, 47, 49, 50, 49, 49]
```

2026-12-04 44 → 2026-12-23 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8a0ead640421` · [字段定义](../../DATASET.md)*
