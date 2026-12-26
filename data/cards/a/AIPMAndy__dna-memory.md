# AIPMAndy/dna-memory

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/AIPMAndy/dna-memory) · [官网](https://github.com/AIPMAndy/dna-memory/blob/main/QUICKSTART.md) · 个人维护 · 中文 README

**为 Claude Code/Codex 等客户端提供共享本地长期记忆的 MCP 服务**

本地优先的 AI Agent 记忆 MCP 服务器：以一个 Markdown/Obsidian 目录作为长期记忆真源，SQLite 作为可删除重建的索引，Codex、Claude Code、Claude Desktop、Hermes 多个客户端通过同一 stdio MCP 服务读写，避免各工具记忆互相冲突。提供 7 个 MCP 工具（召回/获取/写入/反馈/关会话/状态/重建索引）；写入内容需经信号筛选、加权、验证等策略闸门，只保存短小可复用结论而非完整 transcript，凭证与敏感内容被拒绝写入，失效记忆通过显式 supersedes 替代。需从源码 git clone 并用 Python 运行。README 中 License 章节写 Apache-2.0，末尾又写 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown/Obsidian 目录为真源、SQLite 为可重建索引的本地存储
- 多客户端通过同一 MCP 服务共享记忆，支持 7 个记忆工具
- 写入前经筛选/加权/验证闸门，敏感内容拒绝写入
- supersedes 机制显式替代失效认知，精确文本去重

## 适用场景

- 同时使用 Codex 和 Claude Code，希望两边共享项目偏好记忆
- 用 Obsidian 直接查看和编辑 AI 记忆库
- 需要召回命中与 useful/misleading 反馈来评估记忆质量

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **TL;DR｜一句话**：DNA Memory 是 AI 酋长 Andy 开源的本地优先 AI Agent 记忆 MCP 服务。适合同时使用 Codex、Claude Code、Claude Desktop、Hermes 的
> L97:           | stdio MCP
> L159: 推荐将 dna-memory-loop 分发到各客户端。

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/dna-memory 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 101 --> 105
    line [102, 103, 104, 103, 103]
```

2026-11-27 102 → 2026-12-26 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ee918e74c259` · [字段定义](../../DATASET.md)*
