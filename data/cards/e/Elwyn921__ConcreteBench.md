# Elwyn921/ConcreteBench

⭐ 63 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Elwyn921/ConcreteBench) · [官网](https://concretedataset.org/) · 个人维护 · 中文 README

**面向机器学习的开源混凝土强度数据集及 Python 加载器**

ConcreteBench 汇集来自 81 个公开数据源的 87,918 条混凝土抗压强度与配合比记录，去重后得 69,255 条独立测试，每条记录可溯源到原始来源文件（工作表与行）。数据覆盖普通、高性能、超高性能、自密实、再生骨料、纤维增强、地聚物混凝土及砂浆。提供 Python 加载器（pip 安装），load_tests() 直接返回独立测试，并附带分组键以防止训练/测试划分时的来源泄漏。许可为 CC BY-NC 4.0，不允许商业用途。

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

- 87,918 条记录、69,255 条独立测试，逐行溯源到公开来源
- load_tests() 直接返回去重后的独立测试，附防泄漏分组键
- 每行带质量标记列、许可层级与归因文本
- 官方划分与基线模型计划在后续版本提供

## 适用场景

- 为混凝土强度预测训练和评估机器学习模型
- 构建无来源泄漏的训练/测试划分
- 按材料族（如 UHPC、地聚物）筛选与分析试验数据
- 核查某条试验记录的原始出处

## 场景标签

 · 领域:材料/土木工程数据集

## 证据(README 行号)

> L15: ConcreteBench is the largest and most complete open concrete compressive strength dataset, built for machine learni
> L16: and benchmarking: 87,918 records from 81 public deposits, de-duplicated into 69,255 independent tests. It covers no

## 星数曲线

```mermaid
xychart-beta
    title "Elwyn921/ConcreteBench 星数(近 17 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 0 --> 69
    line [3, 5, 7, 10, 17, 18, 20, 23, 27, 29, 33, 34, 40, 45, 52, 58, 63]
```

2026-12-12 3 → 2026-12-28 63（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `98b9acecf261` · [字段定义](../../DATASET.md)*
