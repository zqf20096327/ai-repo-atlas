# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**给 AI agent 的自托管个人记忆与知识库（MCP 服务）**

以单个自托管 PostgreSQL 数据库存储 OKF Markdown 知识包的 MCP 服务器，面向个人或小团队及其 agent。检索仅含一次 embeddings 调用加排序，无模型介入；agent 通过 MCP 工具按版本检查写入概念、任务与笔记。提供语义与词法双路搜索、Obsidian 类目录导入导出（字节一致）、62 规则 linter 与写操作审计流。支持 Docker Compose、go install、Linux 包与安装脚本部署；语义搜索需另接 embeddings 端点。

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

- MCP 接入：Streamable HTTP 与 stdio 两种传输
- 无模型检索：一次 embeddings 调用加排序，词法搜索开箱即用
- OKF Markdown 目录字节级导入导出，Obsidian vault 可整包导入
- 支持本地 embeddings profile（CPU 运行 BAAI/bge-m3），文本不出机器

## 适用场景

- 让 agent 保存项目决策，新会话或另一个 agent 可检索到并给出出处
- 把现有 Obsidian 笔记目录整体导入为 agent 可用的知识库
- 小团队本地自托管共享项目记忆，不依赖托管服务

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L1: # capsa — project memory for your AI assistant
> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL database you run yourself: not
> L29: - **One binary, one database.** OKF Markdown bundles live in one PostgreSQL database — the concepts, the vectors an

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 43 --> 50
    line [44, 45, 46, 45, 46, 47, 49, 49]
```

2026-12-04 44 → 2026-12-19 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `dd69703e8f90` · [字段定义](../../DATASET.md)*
