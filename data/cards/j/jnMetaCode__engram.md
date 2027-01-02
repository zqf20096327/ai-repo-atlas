# jnMetaCode/engram

⭐ 11 · JavaScript · MIT · 推送 2026-09-10 · [GitHub](https://github.com/jnMetaCode/engram) · [官网](https://github.com/jnMetaCode/local-agent-toolkit) · 个人维护 · 中文 README

**本地隐私记忆层：索引笔记文件，带引用与时间推理地检索**

一个 100% 本地运行的记忆层工具：将 Markdown、文本、PDF、HTML、EPUB 等文件分块存入单个 JSON 文件，提供带 file:line 引用与时间戳的检索召回，支持 --since/--until 时间过滤。内置 BM25 词法引擎可离线零配置工作；可选接入本地 Ollama 提供语义嵌入与 ask 问答。通过 `engram serve` 暴露 /remember、/recall 本地 HTTP API，并实现 stdio 上的 MCP 服务器，可被 Claude Desktop、Cursor 等客户端用作持久记忆工具。含 reinforce 反馈机制对相似查询做有界重排。当前为早期 MVP，路线图含 SQLite 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 带 file:line 引用与日期的时间感知召回（--since 过滤）
- 零依赖：纯 Node 内置实现，内置 BM25 离线可用，Ollama 仅是增强项
- MCP 服务器（stdio）+ 本地 HTTP API 双通道供 agent 挂载记忆
- reinforce 自改进召回：有界加权和 forget 可撤销反馈

## 适用场景

- 把个人笔记/日志变成可查询的第二大脑
- 给本地 AI agent 挂载私有持久记忆（MCP）
- 只回忆最近一段时间的工作/决策记录

## 场景标签

`Agent 记忆` `知识库管理` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### Your local, private memory layer
> L49: - **A memory backend for your agents, too.** `engram serve` exposes a tiny local
> L90: ### Use it as an MCP server (Claude, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "jnMetaCode/engram 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-28 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7ee26b9a7dae` · [字段定义](../../DATASET.md)*
