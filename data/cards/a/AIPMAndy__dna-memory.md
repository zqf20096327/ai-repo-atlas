# AIPMAndy/dna-memory

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/AIPMAndy/dna-memory) · [官网](https://github.com/AIPMAndy/dna-memory/blob/main/QUICKSTART.md) · 个人维护 · 中文 README

**给 Claude Code/Codex 等客户端共用一份本地长期记忆的 MCP 服务**

以 stdio MCP 服务形式运行的记忆层，把一个 Markdown/Obsidian 目录作为长期记忆真源、SQLite 作为可重建索引，供 Codex、Claude Code、Claude Desktop、Hermes 通过同一服务读写。提供 7 个 MCP 工具（召回、按 ID 获取、写入、反馈、关会话、状态、重建索引），记忆内容只保存经过筛选、验证的短结论而非完整会话；附带各客户端会话导入脚本、跨客户端 Skill 同步和敏感内容拒绝写入机制。通过 git clone 源码安装，用 python3 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown/Obsidian 目录为真源、SQLite 为可重建索引的本地优先存储
- 7 个 MCP 工具覆盖召回、写回、useful/misleading 反馈与 supersedes 替代
- 多客户端会话导入脚本，带检查点、幂等 ID 与回测模式
- 凭证/私钥/token 等敏感内容拒绝写入，自动提炼每会话限 3 条

## 适用场景

- 让 Codex 与 Claude Code 共享同一份项目记忆，避免各记一套
- 把跨工具对话中的偏好、决策、错误教训沉淀为可复用结论
- 在本地 Markdown/Obsidian 中集中查看与管理 Agent 记忆

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L11: > **TL;DR｜一句话**：DNA Memory 是 AI 酋长 Andy 开源的本地优先 AI Agent 记忆 MCP 服务。适合同时使用 Codex、Claude Code、Claude Desktop、Hermes 的
> L95:           | stdio MCP
> L145: ## MCP 工具

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/dna-memory 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-12-04", "2026-12-05"]
    y-axis "stars" 96 --> 104
    line [98, 97, 103, 102, 103, 103]
```

2026-11-02 98 → 2026-12-05 103（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `509eb7bd40d7` · [字段定义](../../DATASET.md)*
