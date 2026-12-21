# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**自托管的 AI agent 个人记忆与知识库，经 MCP 提供检索与读写**

capsa 面向个人或小团队及其 agent：以 OKF Markdown（带 YAML frontmatter 的类型化概念与链接）存入一个用户自有的 PostgreSQL 数据库，经 MCP（Streamable HTTP `/mcp` 或 stdio）供 agent 读写。检索由 embeddings 调用加排序与词法搜索完成，检索环节无模型；写入由 agent 用工具完成，附 62 条规则的 linter、审计 feed 与结果字节上限。支持目录整体导入导出（逐字节还原）、配套 setup/resume/checkpoint/curate 技能。文件文本读取不经模型，OCR 由操作者自备。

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

- 语义+词法双重检索，检索环节无 LLM 调用
- OKF Markdown 目录整体导入/导出，文件逐字节还原
- 单二进制+单 PostgreSQL 数据库，docker compose 一键启动
- 62 条规则的 linter、memory_changes 审计 feed 与结果字节预算

## 适用场景

- 让 agent 跨会话记住项目决策并可溯源展示
- 将 Obsidian vault 一次性导入为 agent 可检索知识库
- 小团队私有部署 agent 共享记忆，数据不出本机

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL database you run yourself: not
> L28: - **No model in retrieval.** A search costs one embeddings call and a sort. A raw note becomes a concept by the age
> L29: - **One binary, one database.** OKF Markdown bundles live in one PostgreSQL database — the concepts, the vectors an

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 45, 46, 47, 49, 50, 49]
```

2026-12-04 44 → 2026-12-21 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `93e13711a877` · [字段定义](../../DATASET.md)*
