# Scottt-booot/teacher-ranking-under-composed-corruptions

⭐ 6 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Scottt-booot/teacher-ranking-under-composed-corruptions) · 组织维护 · 中文 README

**研究复现仓库：检验蒸馏在复合图像损坏下的表现**

一项知识蒸馏研究的复现仓库：每个种子训练三个 ResNet-20 学生（仅标签 CE、AugMix 教师 A、AugMix+RLAT 教师 AR），在 CIFAR-10.1 与 CIFAR-10 test 两个图像集上比较干净与有序复合损坏条件下的准确率。核心发现为蒸馏提升干净精度但在复合损坏下排名反转。提供验证脚本（离线、CPU 即可复现主结论与文件完整性）、表格与图表重建流程、配对误差分解与 bootstrap 统计检验，软件 MIT、报告与数据 CC BY 4.0 分许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供离线验证脚本，CPU 上复现主结论与文件字节完整性检查
- 配对误差分解：区分新增错误与纠正数，Spearman ρ=0.860
- requirements-analysis.txt 重建全部表格、图表与统计检验
- 软件 MIT + 文本与数据 CC BY 4.0 的分材料许可

## 适用场景

- 复现或核验蒸馏在分布偏移下结论的教学研究
- 学习图像损坏条件下的配对实验与误差分解方法
- 作为带来源验证与统计检验的研究仓库模板

## 场景标签

 · 领域:科研/机器学习研究

## 证据(README 行号)

> L1: # Does Teacher Ranking Survive Distillation under Composed Image Corruptions?
> L7: Reproduction
> L63: From the repository root with Python 3.12+ and NumPy, verify the main findings, file provenance and supplementary e

## 星数曲线

```mermaid
xychart-beta
    title "Scottt-booot/teacher-ranking-under-composed-corruptions 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-31 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `470c6d383b55` · [字段定义](../../DATASET.md)*
