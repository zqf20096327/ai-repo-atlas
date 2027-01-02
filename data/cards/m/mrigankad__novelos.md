# mrigankad/novelos

⭐ 78 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/mrigankad/novelos) · [官网](https://ai.lounge.ai/p/a3cf92bd-693b-44b8-a88e-31b79da752bd) · 个人维护

**为小说作者提供多 agent 写作工作室：规划、起草与连续性检查**

面向小说作者的写作工作室，用共享同一本书记忆的多个 agent 协作：Architect 将章节拆为带字数预算的节拍，Scribe 逐节起草，Editor 做行文与结构编辑，Guardian 对照 Codex 检查连续性并引用原文证据，Curator 学习作者文风（Voice DNA）指导起草，Researcher 带引用检索事实。提供 Web、Docker 与 Tauri 桌面三种形态，数据本地存储（SQLite/Postgres），支持通过 MCP 服务器被 Claude Code、Cursor、Codex 读写。版本 0.0.1，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六个角色 agent（规划/起草/编辑/连续性/文风/研究），每个可指定不同模型
- 确定性连续性检查（死亡角色行动、沉睡伏笔、物件重现）并引用证据，可标记为 intentional
- 单一共享记忆：事实、作者裁定、偏好与研究笔记，按相关性/重要性/新近度召回，可钉住编辑删除
- 导出 EPUB/DOCX/PDF/HTML/Markdown 与 .novelos.zip 备份，支持 Beta reader 私密链接

## 适用场景

- 分节拍规划并起草章节，保持既定故事节奏
- 自动发现前后章节的连续性矛盾并引用原文核对
- 用自己样本文风训练 Voice DNA 来指导 AI 起草
- 并行研究代理检索资料并将带引用的发现归入 Codex

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Write a novel with a cast of agents that share one memory of your book. They plan, draft in your voice, and catch w
> L54: - **Agent room.** Architect (plans), Scribe (drafts), Editor (line and structural edits), Guardian (continuity), Cu

## 星数曲线

```mermaid
xychart-beta
    title "mrigankad/novelos 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 64 --> 78
    line [65, 66, 67, 68, 69, 70, 72, 75, 77, 77]
```

2026-12-10 65 → 2027-01-02 77（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fb1c198a3033` · [字段定义](../../DATASET.md)*
