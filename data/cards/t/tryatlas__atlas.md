# tryatlas/atlas

⭐ 9,037 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/tryatlas/atlas) · [官网](https://www.tryatlas.cc/) · 组织维护

**给工程团队记录与协作管理 coding agent 会话的控制台**

Atlas 提供桌面应用与 CLI 两种形态，接入 Claude Code、Codex 等 coding agent：把每个 agent 会话记录为 checkpoint 并与产出的 commit 关联，团队在共享时间线上查看、评论彼此的会话；提供跨 agent 共享记忆（本地嵌入与 HNSW 检索）、@ 提及注入上下文、远程接管会话、用量与成本统计。会话默认写入本地 `.atlas/sessions.db`，持久化前清洗密钥，本地模式无需账户可离线运行；云同步需显式开启，且只同步会话记录、不上传源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话→commit 的 checkpoint 关联，链接可在 rebase/amend 后重定向
- 多 agent 并行会话，跨 agent 共享记忆与 CLAUDE.md/AGENTS.md 注入
- 组织时间线、会话评论与按项目/人/模型的成本仪表盘
- 本地优先：无账户离线可用，密钥在写入磁盘前清洗

## 适用场景

- 追溯生产事故由哪个 agent 的哪次 prompt 引起
- 团队在同一仓库下共享并评论彼此的 agent 会话
- 统计团队使用 coding agent 的 token 花费与产出
- 在桌面 IDE 中并排运行多个 agent 并延续上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: That's why we built Atlas: every coding agent your team runs, recorded and linked to the commits it produced, on a 
> L43: **Atlas CLI.** Happy in your terminal? `atlas-cli` hooks into the agents you already run (Claude Code, Codex, Curso
> L99: Atlas can also spawn any agent in the ACP registry (Cursor, OpenCode, Kilo Code, and more), pulling in each one's o

## 星数曲线

```mermaid
xychart-beta
    title "tryatlas/atlas 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9031 --> 9096
    line [9091, 9084, 9080, 9075, 9074, 9066, 9065, 9070, 9072, 9069, 9066, 9064, 9063, 9062, 9060, 9054, 9057, 9052, 9048, 9046, 9045, 9043, 9040, 9039, 9036, 9036]
```

2026-12-04 9,091 → 2027-01-02 9,036（-55）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2db88939648f` · [字段定义](../../DATASET.md)*
