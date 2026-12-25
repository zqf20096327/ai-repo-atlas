# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**自托管 PostgreSQL 上的 AI agent 个人记忆与知识库，经 MCP 提供检索**

面向单人或小团队及其 agent 的个人记忆与知识库，数据以 OKF Markdown 形式存于用户自运行的 PostgreSQL 数据库，经 Model Context Protocol（HTTP /mcp 或 stdio）供 agent 按语义与关键词检索、整读概念、在版本检查下写入。检索仅一次 embeddings 调用加排序，无 LLM 参与；概念内容由 agent 自行生成写入。支持 Obsidian vault 整体导入、字节级导出、62 条规则的 linter 与写入审计。提供单二进制、Docker Compose、go install、deb/rpm/apk 及安装脚本多种途径。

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

- 语义与关键词双检索，检索路径无模型参与
- OKF Markdown 捆绑可整体导入导出，字节级一致
- 内置 Text Embeddings Inference 本地 embeddings profile（BAAI/bge-m3）
- capsa init 可直接向 Claude Code/opencode/codex 写入客户端配置

## 适用场景

- 让 coding agent 跨会话保存并找回项目决策
- 把 Obsidian vault 导入为 agent 可检索的知识库
- 自托管环境下为小团队 agent 提供共享记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL database you run yourself: not
> L28: - **No model in retrieval.** A search costs one embeddings call and a sort. A raw note becomes a concept by the age

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 45, 46, 47, 49, 50, 49, 49]
```

2026-12-04 44 → 2026-12-25 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `de990fefa564` · [字段定义](../../DATASET.md)*
