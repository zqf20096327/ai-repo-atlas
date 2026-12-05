# tommy0103/obelisk

⭐ 984 · JavaScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/tommy0103/obelisk) · [官网](https://obelisk.antinomie.org) · 个人维护 · 中文 README

**把编码 Agent 的历史会话建索引，供 Agent 查询、供人浏览**

Obelisk 将本地多个编码工具（Claude Code、Codex、Devin 等）的会话、子代理、工具调用与工作流记录投影到同一个 SQLite 库，并提供 FTS5 全文检索。面向两类使用者：编码 Agent 通过 CLI 与查询技能编写 JS 查询检索自身历史；人类通过 Electron 桌面应用浏览会话、管理记忆文件与查看使用统计。需 Node.js 22.13+，首次建索引约 5 秒/100 会话，之后增量重建；桌面应用运行时持有索引写权限。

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

- 统一索引 14 个编码 Agent 工具的会话历史到单个 SQLite 库
- Agent 侧提供 /obelisk 查询技能与 overview/search/sql 等查询接口
- 记忆层以 markdown 文件形式沉淀检索结论，后续会话可召回
- Electron 桌面应用支持会话浏览、热力图与周报卡片

## 适用场景

- 让编码 Agent 查询自己过往会话里改过哪些文件、为什么改
- 浏览和检索散落在多个工具目录中的 JSONL 会话记录
- 生成每周/每月的开发工作回顾卡片

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Obelisk indexes your local coding-agent history into one SQLite database and
> L14: - **Agents** — the `obelisk` CLI plus an agent skill that teaches coding agents

## 星数曲线

```mermaid
xychart-beta
    title "tommy0103/obelisk 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 667 --> 1012
    line [849, 695, 906, 916, 919, 921, 922, 928, 947, 950, 954, 955, 957, 967, 970, 971, 972, 974, 975, 981, 984]
```

2026-11-02 849 → 2026-12-05 984（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e7a8a6910866` · [字段定义](../../DATASET.md)*
