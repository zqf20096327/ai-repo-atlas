# jayy-prajapat/research-first-writer

⭐ 6 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/jayy-prajapat/research-first-writer) · 个人维护

**让 AI 按真实搜索结果写作并核查事实的文章撰写 skill**

一个面向文章写作的 agent skill：以 Claude Code 插件、Claude skill 或纯 Markdown 手册形式提供。流程为读取真实排名页面、建立事实台账（每个数字溯源到引文与 URL）、规则检查加分立的评审环节、在三个检查点暂停等待人工确认，并以 `[[NEEDS_HUMAN]]` 标记缺少一手证明的位置。附带的 Python 脚本（仅标准库）做规则检查与原创度检测，evals 目录验证 skill 触发行为。MIT 许可，由个人维护者维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实台账：每个百分比、价格、小数均溯源到引文与 URL
- `[[NEEDS_HUMAN]]` 标记代替虚构的"我们测试过"声明
- check_article.py 规则检查 + check_originality.py 重复检测（纯标准库，可在 CI 运行）
- 三个检查点暂停机制与带引用证据的分立评审

## 适用场景

- 按关键词生成经过真实 SERP 调研的文章
- 发布前检查草稿中的无来源数字与虚构测试声明
- 为撰稿人产出结构化的写作 brief

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **An agent skill that writes articles the way a careful editor would: read what really ranks, find what it misses, c
> L5: Works as a Claude Code plugin, a Claude skill, or a plain-Markdown playbook for any agent or human writer.
> L85: `SKILL.md` is plain Markdown. Paste it into your agent's instructions, or print it and follow it by hand.

## 星数曲线

```mermaid
xychart-beta
    title "jayy-prajapat/research-first-writer 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-10 5 → 2026-12-17 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c7fc4e7acad0` · [字段定义](../../DATASET.md)*
