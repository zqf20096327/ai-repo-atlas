# AimadLakSD/aec-llm-benchmarks

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/AimadLakSD/aec-llm-benchmarks) · 个人维护

**面向 AEC 从业者梳理 11 个语言/视觉模型公开基准的评述**

一份对 11 个测试语言与视觉模型回答建筑、工程、施工（AEC）问题能力的公开基准的评述仓库：将 16,965 道题统一转换为相同 JSONL 格式，逐一对输入形式、评分方式、重复与坏键做审计，并给出标签映射与图表生成脚本。仓库本身不含题目数据，脚本从各基准原仓库下载；作者声明未自行运行任何模型，所有分数来自基准作者已发布的结果。局限包括未核验图纸本身、搜索非系统性、不含 2026-11-07 后发布的基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 11 个基准统一转换为含十字段的 JSONL 格式（16,965 题）
- 对基准答案键的重复、缺失选项、未填充字段做逐项审计
- 9,198 道英文题按所需能力打标并按题 id 公布
- 图表与统计由仓库内 Python 脚本生成，结果可复现

## 适用场景

- 调研 AEC 领域有哪些可用的模型评测基准及其覆盖缺口
- 选择基准评测自己的模型前了解各基准的评分方式与局限
- 研究图纸符号定位类任务为何缺少公开基准

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # AEC benchmarks for language and vision models: a review
> L19: - **Collects** 11 public benchmarks and converts each to one JSONL file with the same ten fields
> L30: I ran no chat or vision model for any of this. Every model score here is one the benchmark's authors

## 星数曲线

```mermaid
xychart-beta
    title "AimadLakSD/aec-llm-benchmarks 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c1941f8c5c0d` · [字段定义](../../DATASET.md)*
