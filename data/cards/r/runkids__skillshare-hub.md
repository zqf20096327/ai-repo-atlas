# runkids/skillshare-hub

⭐ 24 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/runkids/skillshare-hub) · 个人维护

**AI agent 技能策展目录：搜索发现并安装 221 个技能**

一个 skillshare 技能的策展索引，同时承担两个用途：作为 skillshare CLI 与 Web UI 的默认内置 Hub 供直接搜索安装，以及作为自建组织内部 Hub 的参考模板（fork 后替换技能与 CI 管道，沿用同一 schema 与工具）。目录含 221 个技能、分 11 个类别，每条带风险等级标注；安装前会审计技能内容，Web UI 支持安装前预览内容、许可与标签。本仓库为数据/目录仓库，需配合 skillshare 工具使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 221 个技能、11 个类别，逐条带 risk 等级标注
- 作为 skillshare 的内置默认 Hub，CLI 与 Web UI 均可搜索
- fork 同一 schema 与 CI 管道即可搭建组织内部 Hub
- 安装前审计，Web UI 支持预览内容/许可/标签

## 适用场景

- 为 AI CLI agent 搜索并安装现成技能
- fork 后搭一个团队/组织内部的技能分发 Hub
- 按标签和关键词浏览筛选 agent 工作流技能

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3:  A curated catalog of skillshare skills — and a reference for building your own.
> L11: A curated index of skillshare skills that serves two purposes:
> L58: **221 skills** across 11 categories — browse via `skillshare search --hub` or the Web UI

## 星数曲线

```mermaid
xychart-beta
    title "runkids/skillshare-hub 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-23 22 → 2026-12-22 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `286f87c09fb7` · [字段定义](../../DATASET.md)*
