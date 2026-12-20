# flumpfox/dsh-knowledge-base

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/flumpfox/dsh-knowledge-base) · 个人维护 · 中文 README

**为 DSH agent 从 Confluence/Jira/Obsidian/Rocket.Chat 构建本地知识库的插件**

DSH Desktop 的插件，把四类外部来源导入本地知识库：Confluence Server/DC（REST API 或 HTML 导出 zip）、Jira Server/DC（REST API 2 + JQL）、Obsidian vault（本地文件夹或 git 仓库，支持 frontmatter 与 wikilinks）以及 Rocket.Chat（线程成文、非线程消息按频道按日成摘要）。每个来源拥有独立目录、FTS5 搜索索引与定时导入任务；agent 工具 kb_search/kb_read/kb_review/kb_status 返回最后修改日期与 review 标记以标注过期事实；支持拼写容错检索、增量/全量导入、zip 级可移植导出。检索为词法（FTS5 前缀匹配）而非语义；数据只在导入时快照，导入后源端变更不可见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类来源导入：Confluence/Jira/Obsidian/Rocket.Chat，各自独立索引与导入计划
- agent 工具返回文章日期、状态与 review 标记的出处信息
- 拼写容错检索：前缀 AND 优先，失败时纠正或丢弃一个词项
- 知识库可导出 zip 在另一台机器导入，档案不含凭据

## 适用场景

- 让 DSH agent 检索公司 Confluence wiki 与 Jira 工单
- 把 Obsidian 笔记库作为可搜索的本地知识库
- 将 Rocket.Chat 频道讨论沉淀为可检索文章
- 离线机器上使用已导出的知识库快照

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Local knowledge bases for the DSH agent, built from external sources. Four kinds of source are
> L49: - **Agent tools with provenance.** `kb_search`, `kb_read`, `kb_review` and `kb_status` return the
> L73: - DSH Desktop `0.2.2-rc.x` (tested with `0.2.2-rc.5`).

## 星数曲线

```mermaid
xychart-beta
    title "flumpfox/dsh-knowledge-base 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5350e56af108` · [字段定义](../../DATASET.md)*
