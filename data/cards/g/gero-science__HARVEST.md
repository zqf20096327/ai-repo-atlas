# gero-science/HARVEST

⭐ 11 · Python · CC-BY-4.0 · 推送 2026-12-17 · [GitHub](https://github.com/gero-science/HARVEST) · [官网](https://www.biorxiv.org/content/10.64898/2026.03.15.711910) · 组织维护

**从 USPTO 专利抽取约 300 万条蛋白-配体生物活性记录的数据集与抽取管线**

HARVEST 提供两部分：一是用多 agent LLM 管线从 164,877 份 USPTO 专利中抽取的约 315 万条蛋白-配体活性记录数据集（Parquet 格式，遵循 BindingDB 表结构，经 Git LFS 分发）；二是完整的抽取管线代码，覆盖 assay 识别、活性抽取、化合物名解析、结构解析与 UniProt 蛋白映射，含幻觉校验阶段。运行管线需 Python 3.10+、RDKit/OPSIN、OpenRouter API key 与 USPTO API token；含 109 专利基准数据集，全量基准运行约 20 分钟、LLM 费用约 $17。官方提示初始论文随附的 H-bench 子集为 legacy，建议等待完整数据集发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 约 315 万条活性记录，含 326,342 个新分子支架与 967 个数据库中缺失的蛋白靶点
- 五阶段管线：extract→proteins→verify→export→postprocess，verify 阶段对照专利原文标注幻觉行
- 输出 BindingDB 风格 Parquet，含 SMILES、InChIKey、UniProt ID 与蛋白序列
- 基准运行评分脚本报告各粒度的 recall/precision

## 适用场景

- 获取专利来源、论文数据库中未收录的蛋白-配体活性数据
- 复现或扩展基于 LLM agent 的专利信息抽取管线
- 对已发布的抽取结果做幻觉过滤后重建 Parquet 表

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: HARVEST is an open dataset of about 3 million protein-ligand bioactivity records for small molecules, extracted from
> L5: **HARVEST** (High-throughput Automated extRaction of bioactivity from patentS using agenTic LLMs) is a multi-agent L
> L149: **HARVEST dataset** — `data/HARVEST_202608.parquet` (~1.8 GB, Git LFS)

## 星数曲线

```mermaid
xychart-beta
    title "gero-science/HARVEST 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-18 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `22db8b9a485e` · [字段定义](../../DATASET.md)*
