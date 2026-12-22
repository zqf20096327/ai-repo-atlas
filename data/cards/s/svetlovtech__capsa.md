# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**自托管 PostgreSQL 存储，为 AI agent 提供记忆与知识库**

capsa 面向个人或小团队，将 OKF Markdown 概念（含 YAML frontmatter 与链接）存入用户自己运行的 PostgreSQL 数据库，通过 MCP（Streamable HTTP 或 stdio）供 agent 检索与写入。检索采用一次 embeddings 调用加排序，配合词法搜索，检索环节无模型介入；写入由 agent 在版本检查下完成，并记录审计 feed。支持 Obsidian vault 打包导入、逐字节导出还原，附带 62 规则的 linter。部署方式包括 Docker Compose、单二进制、go install、Linux 包与安装脚本；嵌入端点可选本地 TEI 服务 BAAI/bge-m3。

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

- MCP 协议接入：Streamable HTTP /mcp 与 stdio 两种方式
- 检索一次 embeddings 调用加排序，无模型在检索环路中
- OKF Markdown 导入导出，逐字节还原原文件
- capsa init 自动为 claude/opencode/codex 客户端写入配置与令牌

## 适用场景

- 让不同会话的 agent 找到并引用之前保存的项目决策
- 把 Obsidian vault 整体导入为 agent 可检索的知识库
- 在本地运行嵌入模型，使文本数据不出本机

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL database you run yourself: not
> L29: - **One binary, one database.** OKF Markdown bundles live in one PostgreSQL database — the concepts, the vectors an
> L40: capsa beside mem0, Zep and Basic Memory — each as its own documents state it, every fact with its link and the day 

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 45, 46, 47, 49, 50, 49, 49]
```

2026-12-04 44 → 2026-12-22 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a4b3ac989600` · [字段定义](../../DATASET.md)*
