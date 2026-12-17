# mrigankad/novelos

⭐ 70 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/mrigankad/novelos) · 个人维护

**给小说作者的本地多 agent 写作工作室，共享记忆按拍生成书稿**

面向小说作者的工作室：Architect 规划章节为带字数预算的拍点，Scribe 逐拍起草，Editor/Guardian/Curator/Researcher 分别负责修改、连贯性检查、文风与带引用的事实核查。记忆系统汇总各章事实、作者裁定与偏好，按相关性/重要性/新近度排序召回。连贯性引擎做确定性检查（死角色开口、伏笔丢失等）并引用原文证据。数据存本地 SQLite/Postgres，支持 EPUB/DOCX/PDF 等导出、MCP 客户端接入与桌面安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五角色编辑流水线，每个 agent 可绑定不同模型连接
- 确定性连贯性检查，发现项附带逐句引用证据
- Voice Lab 从作者样本学习 Voice DNA 并对章节打分
- 通过 MCP server 供 Claude Code、Cursor、Codex 读写章节与运行连贯性检查

## 适用场景

- 从零起草长篇小说，逐章规划并按拍生成初稿
- 检查书稿中的人物死亡、伏笔与道具连贯性
- 让 Scribe 模仿作者本人的文风写章节
- 生成私密链接给 Beta 读者在手机上阅读并回收笔记

## 场景标签

`AI 写作` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local-first writing studio for novels: a cast of agents that share one memory of your book, check it for continui
> L42: - **Agent room.** Architect (plans), Scribe (drafts), Editor (line and structural edits), Guardian (continuity), Cu
> L44: - **Continuity.** Deterministic checks (dormant plot threads, absent characters, dead characters acting, lost objec

## 星数曲线

```mermaid
xychart-beta
    title "mrigankad/novelos 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 64 --> 71
    line [65, 66, 67, 68, 69, 70]
```

2026-12-10 65 → 2026-12-17 70（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `176a18b50375` · [字段定义](../../DATASET.md)*
