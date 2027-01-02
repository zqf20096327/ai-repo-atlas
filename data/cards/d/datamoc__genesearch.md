# datamoc/genesearch

⭐ 17 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/datamoc/genesearch) · 个人维护

**供 AI 助手使用的家谱研究技能与工具包**

一个家谱研究技能包与本地工具集：定义证据分级制度（A 一手记录/B 二手通告/C 推断），用 Python 标准库实现 SQLite 证据数据库、GEDCOM 导入导出、本地校验界面、隐去在世人员的 PDF 报告与 Geneanet 备份导出。通过 SKILL.md/AGENTS.md 与通用提示词接入各类 AI 助手，工具支持法语、英语、德语。数据库需用户自行初始化，个人数据被 gitignore 排除在仓库之外，仅在一个法国家系上使用过。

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

- 证据分级制度（A/B/C）与禁止编造地名日期的研究纪律
- SQLite 证据数据库、GEDCOM 导入导出与 GFS 轮换备份
- 本地校验界面与隐去在世人员的 PDF 报告
- 工具文案支持法/英/德三语，易于扩展

## 适用场景

- 让 AI 助手按证据规范协助家谱研究
- 管理本地家谱数据库并生成可分享报告
- 从 Geneanet 导出或 GEDCOM 文件备份家谱

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A genealogy-research skill and toolkit that works with **any AI assistant, or none**.
> L19: **Start here:** `recherche-genealogique/` holds the skill, with an English README (français, Deutsch), instructions

## 星数曲线

```mermaid
xychart-beta
    title "datamoc/genesearch 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-31 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e15144b28253` · [字段定义](../../DATASET.md)*
