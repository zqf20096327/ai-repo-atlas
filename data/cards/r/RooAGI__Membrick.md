# RooAGI/Membrick

⭐ 599 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/RooAGI/Membrick) · [官网](https://rooagi.github.io/Membrick/) · 组织维护

**AI 编码 agent 的本地持久记忆层：跨会话保留当前有效结论**

面向 Claude Code、Codex、Gemini CLI 等 8 个 agent 运行环境的开源本地记忆库，把项目决策、会话、文档、代码存入项目内 .membrick/memory/ 存储，全部 agent 共享同一份。检索基于关键词加实体与图信号，按取代关系排序，将当前有效结论排在被覆盖内容之前，不使用嵌入或向量数据库。提供 CLI、Python/Rust/HTTP 接口、MCP 工具、20 个技能包及本地只读 dashboard，捕获会话转录为逐字记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 agent 共享同一 .membrick/memory/ 项目级存储
- 取代关系排序：区分当前答案与历史版本，回答"是否仍然成立"
- 无嵌入、无向量数据库的启发式检索，附 LongMemEval-S/LoCoMo 基准数据
- 提供 CLI、Python、Rust、HTTP、MCP 多种接入方式与本地 dashboard

## 适用场景

- 让 Claude Code 与 Codex 共享同一份项目记忆
- 避免模型引用仓库中已被推翻的旧文档结论
- 本地留存并回看 agent 会话记录与决策历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: # Membrick: persistent memory for AI coding agents
> L21: 8 agent harnesses. 1 shared project memory. No embedding, database, or
> L74: `.membrick/memory/` store, so a decision recorded by one agent is visible to

## 星数曲线

```mermaid
xychart-beta
    title "RooAGI/Membrick 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 652
    line [61, 88, 115, 143, 177, 242, 291, 353, 366, 398, 449, 459, 461, 465, 471, 475, 478, 493, 529, 550, 578, 594, 595, 597, 598, 599]
```

2026-11-27 61 → 2026-12-26 599（+538）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8d03efd13afe` · [字段定义](../../DATASET.md)*
