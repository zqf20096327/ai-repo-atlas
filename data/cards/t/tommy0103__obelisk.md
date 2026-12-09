# tommy0103/obelisk

⭐ 985 · JavaScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/tommy0103/obelisk) · [官网](https://obelisk.antinomie.org) · 个人维护 · 中文 README

**给编码 agent 和开发者索引检索历史会话的工具**

Obelisk 将本地多个编码 agent（Claude Code、Codex、Devin 等 16 个来源）的会话历史索引进统一 SQLite 数据库（含 FTS5 全文检索），并服务两类对象：agent 通过 obelisk CLI 与技能编写 JS 查询本地执行、用自然语言回答；人类通过 Electron 桌面应用浏览会话、管理记忆文件、查看用量统计与周报卡片。数据由监听各 provider 目录保持更新，支持记忆层与可选 recap 流程。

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

- 16 个 provider 会话统一索引到单一 SQLite 库，FTS5 全文检索
- agent 可通过技能用 search()/sql() 等查询自身历史会话
- Electron 桌面应用支持会话浏览、diff/终端输出查看与热力图
- 记忆层经用户批准后注册 markdown 文件供后续会话召回

## 适用场景

- 让编码 agent 回答上次某 bug 改了哪些文件、为什么
- 跨 sessions 检索某文件被反复修改的记录
- 浏览全部 agent 会话并查看 token 用量统计
- 生成可分享的周度/月度工作 recap 卡片

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Obelisk indexes your local coding-agent history into one SQLite database and
> L14: - **Agents** — the `obelisk` CLI plus an agent skill that teaches coding agents
> L17: - **Humans** — an Electron desktop app to browse sessions, manage memories,

## 星数曲线

```mermaid
xychart-beta
    title "tommy0103/obelisk 星数(近 19 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 910 --> 991
    line [916, 919, 921, 922, 928, 947, 950, 954, 955, 957, 967, 970, 971, 972, 974, 975, 981, 984, 985]
```

2026-11-10 916 → 2026-12-09 985（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `836df31928cd` · [字段定义](../../DATASET.md)*
