# peva3/open-broadway-dataset

⭐ 3 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/peva3/open-broadway-dataset) · [官网](https://peva3.github.io/open-broadway-dataset/) · 个人维护

**1927年以来百老汇全部剧目的开源结构化历史数据集**

一个版本化、按生产记录组织的开放数据集：7,360 个剧目各对应一个 Markdown 文件，YAML front matter 提供机器可读结构（演职员、场馆、奖项、每周票房、剧情、来源引文），正文以表格和散文重复同样数据。配套 JSON 索引、JSON-LD、llms.txt 供 AI 检索，Python 流水线负责抓源、实体解析与语料生成，另有静态站点生成脚本与每月发现/回填维护任务。数据缺口显式记录而非隐藏，覆盖深度不均。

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

- 7,360 个剧目记录、459,338 条演职员行、102,081 个人员条目，全部通过 schema v4 校验
- 每条记录带显式来源引文，缺失值明确标注为来源缺失而非零值
- 提供 llms.txt、llms-full.txt、JSON/JSON-LD 机器可读入口
- 附 Python 流水线、静态站点生成器与每月增量维护脚本

## 适用场景

- 做百老汇戏剧史的实证或计算分析研究
- 把语料导入数据库或用 Python 查询票房与演职员数据
- 为 AI 检索/问答提供带来源引文的戏剧史料
- 戏剧史教学与课程材料制作

## 场景标签

 · 领域:文化/历史数据集

## 证据(README 行号)

> L3: An open, versioned dataset of every Broadway production since *Show Boat*
> L21: designed for research, computational analysis, teaching and AI retrieval.
> L28: - **LLM index:** <https://peva3.github.io/open-broadway-dataset/llms.txt>

## 星数曲线

```mermaid
xychart-beta
    title "peva3/open-broadway-dataset 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b05f94b9d690` · [字段定义](../../DATASET.md)*
