# AIPMAndy/dna-memory

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/AIPMAndy/dna-memory) · [官网](https://github.com/AIPMAndy/dna-memory/blob/main/QUICKSTART.md) · 个人维护 · 中文 README

**给 Claude Code/Codex 等客户端提供共享本地长期记忆的 MCP 服务**

本地优先的 AI Agent 记忆 MCP 服务：以 Markdown/Obsidian 目录为长期记忆真源、SQLite 为可删除重建的索引，Codex、Claude Code、Claude Desktop、Hermes 通过同一 MCP 服务读写，避免各客户端各存一套互相冲突的记忆。记忆形成采用筛选—加权—分型—验证—召回—反馈—替代的流程，只保存短小、验证过的结论而非完整会话；凭证与疑似敏感内容拒绝写入。通过 git clone 源码安装，用 python3 运行 CLI 与 stdio MCP。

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

- 多客户端共享同一份 Markdown/Obsidian 长期记忆与同一 MCP 服务
- 7 个 MCP 工具覆盖召回、写入、反馈、去重与替代（supersedes）
- 记忆分为四组八种认知类型，只写入验证后的短小结论
- 凭证、私钥与疑似敏感内容拒绝写入，SQLite 索引可随时重建

## 适用场景

- 同时使用 Codex 和 Claude Code 时共享项目上下文与个人偏好
- 用 Obsidian 直接查看和编辑 AI 长期记忆目录
- 把历史会话中有价值的结论沉淀为可复用认知

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **TL;DR｜一句话**：DNA Memory 是 AI酋长Andy 开源的本地优先 AI Agent 记忆 MCP 服务。适合同时使用 Codex、Claude Code、Claude Desktop、Hermes 的人。
> L25: 作为可删除、可重建的索引。多个 AI 客户端通过同一个 MCP 服务召回、写入和反馈，
> L97:           | stdio MCP

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/dna-memory 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-22", "2026-12-25", "2026-12-31"]
    y-axis "stars" 101 --> 105
    line [102, 103, 104, 103, 103]
```

2026-12-02 102 → 2026-12-31 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `33cbbaedd295` · [字段定义](../../DATASET.md)*
