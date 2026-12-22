# Daily-Nerd/daimon

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Daily-Nerd/daimon) · [官网](https://daily-nerd.github.io/daimon/) · 个人维护

**为 AI 编码 agent 提供跨会话记忆：存档并生成简报**

安装到 Claude Code/Codex/Kimi Code 等编码 agent 宿主后，会话结束时通过 hook 读取会话记录，用 claude CLI 或任意 OpenAI 兼容端点生成检查点，保存已定决策与未结事项；下次会话开始时自动注入简报。每条记忆带 trust class：verbatim 条目钉定原文不可改写，inferred 条目允许演化，另有独立的多会话佐证计数。本地存 JSON 与 SQLite FTS5 索引，无外部记忆后端与常驻进程； recall/why/heal/anchor 等 CLI 提供检索、溯源与修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话结束存检查点、会话开始自动注入简报
- verbatim/inferred 信任分级与佐证计数（≈ corroborated ×N）
- daimon recall 全文检索、why 溯源、heal 自动重试
- 无 embeddings、无图数据库、无必需 daemon，离线优先

## 适用场景

- 让编码 agent 在新会话继续上次的决策与进度
- 跨多天项目跟踪哪些决策已被推翻
- 审计某条记忆的出处与字节完整性

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: > Daimon gives your coding agent a memory of its past sessions. When a session ends, it saves what was decided and 
> L12: **What you do:** install it once. On Claude Code the plugin registers the hooks itself. On Codex and Kimi Code you 
> L101: - **Trust-classed, quote-pinned memory:** every briefing item is marked verbatim (exact quote, immutable everywher

## 星数曲线

```mermaid
xychart-beta
    title "Daily-Nerd/daimon 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-07", "2026-12-22"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-23 21 → 2026-12-22 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `682547dbf954` · [字段定义](../../DATASET.md)*
