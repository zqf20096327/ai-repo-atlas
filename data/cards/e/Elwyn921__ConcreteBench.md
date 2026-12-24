# Elwyn921/ConcreteBench

⭐ 40 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Elwyn921/ConcreteBench) · [官网](https://concretedataset.org/)

**混凝土配合比与抗压强度开放数据集及 Python 加载器**

面向机器学习与基准测试构建的混凝土抗压强度数据集：87,918 条记录来自 81 个公开数据仓库，去重为 69,255 条独立试验，每条记录溯源到来源仓库及原始文件（工作表与行号），跨仓库副本相互链接以避免重复计数。提供统一单位的单表（kg/m³ 配比、天龄期、MPa 强度）、按行质量标记与许可分层、防泄漏分组键 load_tests()/cb.GROUP_KEYS，通过 PyPI 安装并含 Hugging Face/Kaggle 数据集入口。许可为 CC BY-NC 4.0，不允许商业使用。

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

- 87,918 条记录去重为 69,255 条独立试验，每行含溯源信息与 MD5 校验
- 提供防数据泄漏的分组键，保持同一来源在训练/测试集同侧
- 每行带质量标记列与许可分层（CC BY/MIT、CC BY-NC、仅谱系）
- Python 加载器经 PyPI 安装，另提供 Hugging Face 与 Kaggle 数据集

## 适用场景

- 为混凝土强度预测模型准备去重、可溯源的训练数据
- 按材料族（UHPC/地聚合物/再生骨料等）筛选试验数据
- 做无泄漏的训练/测试划分并引用数据来源

## 场景标签

 · 领域:土木工程/材料数据集

## 证据(README 行号)

> L15: ConcreteBench is the largest and most complete open concrete compressive strength dataset, built for machine learni
> L24: **Evaluate models.** `load_tests()` gives the independent tests directly, one row each with flagged rows dropped, p

## 星数曲线

```mermaid
xychart-beta
    title "Elwyn921/ConcreteBench 星数(近 13 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 43
    line [3, 5, 7, 10, 17, 18, 20, 23, 27, 29, 33, 34, 40]
```

2026-12-12 3 → 2026-12-24 40（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8e8ca34bfb4d` · [字段定义](../../DATASET.md)*
