# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**自托管的 AI agent 个人记忆与知识库，经 MCP 提供语义与词检索**

运行在用户自有 PostgreSQL 实例上的个人记忆与知识库，面向一人或小团队及其 agent。存储格式为 OKF Markdown（typed concepts + YAML frontmatter），经 MCP 提供服务（Streamable HTTP /mcp 或 stdio）。检索含 embeddings 语义搜索与词搜索，检索环节无 LLM 参与，概念写入由 agent 用自身工具在版本检查下完成，并有 64 条规则的 linter 与审计 feed。支持导入 Obsidian vault 等 Markdown 目录，import/export 字节级一致；不内置 OCR，文件文本读取交给外部 reader。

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

- OKF Markdown 存储，import/export 字节级一致
- MCP 双通道：Streamable HTTP /mcp 与 stdio（capsa mcp）
- 检索无 LLM 在环：一次 embeddings 调用加排序；另有 BM25 类词搜索（pg_textsearch）
- 提供 capsa-setup/resume/checkpoint/curate 等技能与 memory_changes 审计

## 适用场景

- 让 coding agent 在不同会话间保存并找回项目决策
- 把 Obsidian vault 作为 bundle 导入供 agent 检索
- 自托管个人/小团队知识库，数据留在本地数据库

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL instance you run yourself: not
> L29: - **One binary, one instance.** OKF Markdown bundles live in one PostgreSQL instance — the concepts, the vectors an

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2027-01-01"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 45, 46, 47, 49, 50, 49, 49]
```

2026-12-04 44 → 2027-01-01 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a15b34a11252` · [字段定义](../../DATASET.md)*
