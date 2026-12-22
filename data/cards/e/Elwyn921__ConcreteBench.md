# Elwyn921/ConcreteBench

⭐ 33 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Elwyn921/ConcreteBench) · [官网](https://huggingface.co/datasets/EWAN921/ConcreteBench) · 组织维护 · 中文 README

**面向混凝土材料研究的混凝土配比与抗压强度开源数据集**

ConcreteBench 是一个开放数据集及 Python 加载器：汇总 81 个公开数据存储点的 87,918 条混凝土配比与抗压强度记录，去重为 69,255 条独立测试，每条记录溯源到原始来源文件与行。提供统一的单位表格（kg/m³、天、MPa）、按材料族筛选、防泄漏分组的分组键，以及每行的许可证分级与质量标记。数据以 CC BY-NC 4.0 发布，禁止商用；去重后的基准切分与基线模型计划在后续版本提供。面向机器学习与基准测试用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 87,918 条记录、69,255 条去重独立测试，来自 81 个公开数据存储点
- 每行提供溯源信息：来源存储点、原始文件、工作表与行号、MD5 校验
- 提供 cb.GROUP_KEYS 分组键以避免训练/测试切分中的来源泄漏
- 每行附带许可证分级（CC BY/MIT、CC BY-NC 或仅谱系）与质量标记列

## 适用场景

- 为混凝土强度预测模型准备去重后的训练与测试数据
- 在不发生来源泄漏的前提下对模型做基准评估
- 核查某个强度数值的原始出处与许可证限制

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: ConcreteBench is the largest and most complete open dataset of concrete mix proportions and compressive strength, b
> L16: for machine learning and benchmarking: 87,918 records from 81 public deposits, de-duplicated into 69,255 independen

## 星数曲线

```mermaid
xychart-beta
    title "Elwyn921/ConcreteBench 星数(近 11 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 36
    line [3, 5, 7, 10, 17, 18, 20, 23, 27, 29, 33]
```

2026-12-12 3 → 2026-12-22 33（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2a6cbce53e77` · [字段定义](../../DATASET.md)*
