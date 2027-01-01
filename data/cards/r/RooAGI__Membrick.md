# RooAGI/Membrick

⭐ 603 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/RooAGI/Membrick) · [官网](https://rooagi.github.io/Membrick/) · 组织维护

**为 AI 编码 agent 提供本地持久记忆层，检索当前仍为真的信息**

Membrick 是面向编码 agent 的本地优先持久记忆层：将项目的决策、会话、文档与代码跨会话存储在项目内 `.membrick/memory/` 目录，检索时按 supersession 机制把当前证据排在被替代信息之前并附带来源，且不使用嵌入、向量数据库或 LLM。支持 Claude Code、Codex、Gemini CLI 等九个 agent 共享同一存储，提供 MCP 工具、20 个 skills、本地只读 dashboard，并发布 CLI、Python、Rust 与 HTTP 接口。检索路径当前使用启发式后端，模型支持的查询语义为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 九个 agent 共享同一项目记忆存储，一处记录多方可见
- 基于 supersession 排序：区分当前答案与历史信息并附来源
- 关键词+实体+图信号检索，无嵌入/向量库/神经重排器，LongMemEval-S Recall@5 97.8%（自报）
- 本地 dashboard 展示记忆内容，支持搜索反馈复核

## 适用场景

- 让编码 agent 跨会话记住项目决策与配置的最新值
- 多个 agent 工具间共享同一份项目记忆
- 排查仓库中相互矛盾或过时的文档描述

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: # Membrick: persistent memory for AI coding agents
> L21: 9 agent harnesses. 1 shared project memory. No embedding, database, or
> L138: Search is keyword-based plus entity and graph signals. No embeddings, no

## 星数曲线

```mermaid
xychart-beta
    title "RooAGI/Membrick 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 135 --> 645
    line [177, 242, 291, 353, 366, 398, 449, 459, 461, 465, 471, 475, 478, 493, 529, 550, 578, 594, 595, 597, 598, 599, 603, 603]
```

2026-12-02 177 → 2027-01-01 603（+426）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `064c5f55fe0e` · [字段定义](../../DATASET.md)*
