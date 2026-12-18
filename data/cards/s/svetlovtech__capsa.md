# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**自托管的 AI agent 个人记忆与知识库，经 MCP 提供语义与词面检索**

面向个人或小团队及其 agent 的记忆/知识库：OKF Markdown 概念存于单个用户自管的 PostgreSQL 库，通过 MCP（Streamable HTTP 或 stdio）向 agent 提供按语义与按词的检索、整读概念、版本检查下的写入与审计 feed。检索路径仅一次 embeddings 调用加排序，无 LLM 参与检索；知识内容本身由 agent 自行决定写入。导入/导出以目录为边界，字节级还原。安装路径含安装脚本、Docker Compose、go install 与 Linux 包；可选本地 embeddings 服务（BAAI/bge-m3，CPU）。无内置 OCR，扫描件只存储不读取。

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

- OKF Markdown 概念存于单个自托管 PostgreSQL，import/export 字节级还原
- 检索无模型介入：一次 embeddings 调用加排序，词面搜索开箱即用
- 经 MCP 提供检索/写入工具，附带 capsa-setup/checkpoint/curate 等 skills
- 61 条规则的 linter 与 memory_changes 审计 feed，结果体积受字节数预算限制

## 适用场景

- 让编码助手跨会话记住项目决策并在下次会话中检索到出处
- 把现有 Obsidian vault 作为目录一次性导入为知识库
- 小团队用自托管数据库存放 agent 可读写的项目知识
- 在本地部署 embeddings 服务实现不外传文本的语义搜索

## 场景标签

`Agent 记忆` `语义搜索` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL database you run yourself: not
> L28: - **No model in retrieval.** A search costs one embeddings call and a sort. A raw note becomes a concept by the age
> L36: capsa decides nothing for an agent, forgets nothing by itself (`stale_after` is the author's to write) and keeps no

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 43 --> 50
    line [44, 45, 46, 45, 46, 47, 49, 49]
```

2026-12-04 44 → 2026-12-18 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3acd2c38b789` · [字段定义](../../DATASET.md)*
