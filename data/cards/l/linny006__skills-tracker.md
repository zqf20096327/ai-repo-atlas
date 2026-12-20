# linny006/skills-tracker

⭐ 34 · Python · 推送 2026-11-02 · [GitHub](https://github.com/linny006/skills-tracker) · 个人维护 · 中文 README

**实时追踪 GitHub 上新增 'skills' 仓库的自动化榜单**

通过 GitHub Actions 定时任务每 15 分钟调用 GitHub Search API，扫描名称含 'skills' 的新仓库，采集 star 数、语言构成与元数据，自动重写 README 中的条目表格，用于观察 AI agent 技能生态的命名趋势。面向开发者、投资者与研究者。数据每次提交对应上游真实变更（新增/移除条目）。README 提供多语言版本，追踪机制依赖 GitHub Search API，未提供安装或运行说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每 15 分钟自动更新榜单
- 数据来源为 GitHub Search API，每次提交对应真实数据变更
- 多语言 README（英/中/日/韩/西/葡）

## 适用场景

- 观察 AI agent 技能仓库的命名与热度趋势
- 发现新出现的 Claude Code / Codex 技能仓库
- 研究 agent 技能生态的研究者与投资者获取数据

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L16: A live tracker that monitors GitHub for new repositories named 'skills' every 15 minutes, capturing star counts, la
> L18: This list is **auto-updated every 15 minutes** by a GitHub Actions cron.

## 星数曲线

```mermaid
xychart-beta
    title "linny006/skills-tracker 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-09", "2026-12-19", "2026-12-20"]
    y-axis "stars" 30 --> 35
    line [31, 32, 31, 32, 33, 34, 34]
```

2026-11-21 31 → 2026-12-20 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `21510dc18394` · [字段定义](../../DATASET.md)*
