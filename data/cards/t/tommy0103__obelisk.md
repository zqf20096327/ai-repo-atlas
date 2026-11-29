# tommy0103/obelisk

⭐ 971 · JavaScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/tommy0103/obelisk) · [官网](https://obelisk.antinomie.org) · 个人维护 · 中文 README

**把多个编码 agent 的历史会话索引成可查询数据库供 agent 与人使用**

Obelisk 将本地多种编码 agent（Claude Code、Codex、GitHub Copilot 等 13 个 provider）的历史会话索引进同一个 SQLite 数据库并保持增量更新。面向两类用户：agent 通过 CLI 与技能用 JS 查询自身会话历史；人类通过 Electron 桌面应用浏览会话、管理记忆文件、查看用量统计与周期回顾卡片。要求 Node.js 22.13+，FTS5 全文检索覆盖所有层，桌面应用运行时索引写入由其独占，CLI 保持只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 provider 的会话统一映射到同一 SQLite schema，行带 source 前缀防碰撞
- agent 侧提供 search()/sql() 等 JS 查询接口与 /obelisk 技能
- markdown 记忆文件经审批注册后可在后续会话通过 memories() 召回
- Electron 桌面应用含会话浏览、热力图、token 图表与回顾卡片

## 适用场景

- 让编码 agent 查询自己过去的会话记录回答'上次改了什么'
- 浏览和检索散落在各工具目录里的 agent 会话历史
- 生成每周/每月可分享的工作回顾卡片

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Obelisk indexes your local coding-agent history into one SQLite database and
> L14: - **Agents** — the `obelisk` CLI plus an agent skill that teaches coding agents

## 星数曲线

```mermaid
xychart-beta
    title "tommy0103/obelisk 星数(近 22 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29"]
    y-axis "stars" 668 --> 998
    line [696, 698, 700, 707, 750, 849, 695, 906, 916, 919, 921, 922, 928, 947, 950, 954, 955, 957, 967, 970, 971, 971]
```

2026-10-27 696 → 2026-11-29 971（+275）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8b0d46109b63` · [字段定义](../../DATASET.md)*
