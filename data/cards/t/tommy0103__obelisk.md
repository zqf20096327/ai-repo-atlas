# tommy0103/obelisk

⭐ 1,182 · JavaScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/tommy0103/obelisk) · [官网](https://obelisk.antinomie.org) · 个人维护 · 中文 README

**给 coding agent 提供可查询历史会话的本地上下文引擎**

Obelisk 将本地多种 coding agent（Claude Code、Codex、Devin 等 16 个来源）的会话历史索引进一个 SQLite 数据库，并提供两条使用路径：面向 agent 的 CLI 与技能文件，agent 通过编写 JS 查询（search/sql 等接口）检索自身会话历史；面向人类的 Electron 桌面应用，可浏览会话、管理记忆文件、查看使用统计与周报卡片。全文检索基于 FTS5。桌面应用运行时独占索引写入，此时 CLI 仅只读。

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

- 将 16 个 coding agent 的会话统一索引进单一 SQLite 库
- agent 侧提供 search()/sql() 等查询接口与 /obelisk 技能
- FTS5 全文检索覆盖会话、消息、工具调用等各层
- Electron 桌面应用支持会话浏览、记忆管理与 recap 卡片

## 适用场景

- 让 coding agent 回答'上次改了哪些文件、为什么'这类历史问题
- 汇总一周的 agent 会话生成周报卡片
- 集中检索分散在各 agent 目录里的会话记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Obelisk indexes your local coding-agent history into one SQLite database and
> L15: - **Agents** — the `obelisk` CLI plus an agent skill that teaches coding agents
> L17:  locally, and answers in plain language.

## 星数曲线

```mermaid
xychart-beta
    title "tommy0103/obelisk 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 951 --> 1203
    line [972, 974, 975, 981, 984, 985, 992, 994, 995, 1000, 1002, 1010, 1012, 1020, 1025, 1030, 1032, 1035, 1039, 1042, 1046, 1048, 1182]
```

2026-12-01 972 → 2026-12-31 1,182（+210）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `44270900ee37` · [字段定义](../../DATASET.md)*
