# Stellenbosch-Technologies/rhebok

⭐ 14 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Stellenbosch-Technologies/rhebok) · [官网](https://stelltec.com/rhebok/) · 组织维护

**为编码 agent 提供本地知识库检索与跨会话记忆**

Rust 编写的 MCP server 与 Claude Code 插件：对用户指定的文件夹（笔记、论文、网页剪藏、过往 agent 会话记录）做本地语义索引，用 Ollama 在本机嵌入，通过 prompt hook 自动注入通过置信度门槛的相关片段，并提供 MCP 工具供 agent 按需搜索。检索融合向量、关键词与链接图三类结果；支持跨会话持久记忆与会话蒸馏为 episode memories；带本地 Web 仪表盘。默认无遥测，嵌入本地运行。支持 macOS（Apple silicon）与 Linux，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- prompt hook 自动注入通过置信度门槛的相关片段，并提供 MCP 按需搜索工具
- 索引 Claude Code 与 Codex 会话转录，会话可蒸馏为 episode memories
- 向量、关键词、链接图三路检索融合，仪表盘可查看各阶段结果
- 一个索引供 Claude Code、Codex、Gemini CLI、Cursor、Claude Desktop、Hermes Agent 共用

## 适用场景

- 让编码 agent 自动引用我的笔记、论文与网页剪藏
- 查询上个月的设计决策或上次会话里的修复方案
- 在不联网的本地环境中为多个编码 agent 共享同一知识库

## 场景标签

`知识库管理` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: MCP server
> L23: rhebok hands them over. It is local, semantic search over your own knowledge
> L33: - **On-demand search.** An MCP tool lets the agent search your knowledge base

## 星数曲线

```mermaid
xychart-beta
    title "Stellenbosch-Technologies/rhebok 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `05610ab27dea` · [字段定义](../../DATASET.md)*
