# tomasz-pawlaczyk/ML-course-project

⭐ 4 · Jupyter Notebook · 推送 2026-12-06 · [GitHub](https://github.com/tomasz-pawlaczyk/ML-course-project) · 个人维护

**半导体晶圆数据集的大学机器学习课程项目仓库**

团队课程作业仓库，README 记录协作规则（固定目录结构、main 分支、共享数据划分）与五项任务分工：晶圆良率回归预测、缺陷二分类、8 类缺陷模式分类、无监督缺陷聚类，以及用自编码器学习晶圆图嵌入再做分类/聚类。数据为自备的良率预测 CSV（1,250 晶圆）与 WM-811K 晶圆图数据（已清洗、含 61 个特征），指定按 lot 划分 fold 防止数据泄漏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个数据集：1,250 晶圆良率数据与 WM-811K 晶圆图数据（已清洗、61 个特征）
- 按共享 fold 列划分数据，fold 0 仅作最终测试集
- 五名成员分工覆盖回归、分类、聚类与自编码器嵌入四类任务

## 适用场景

- 半导体制造良率预测与晶圆缺陷检测的课程练习
- 参考共享数据划分方式避免 lot 级数据泄漏

## 场景标签

 · 领域:教育/机器学习

## 证据(README 行号)

> L1: **!! RULES !!**
> L9: # Dataset 1 – Wafer yield
> L21: # Dataset 2 – Wafer maps (WM-811K)

## 星数曲线

```mermaid
xychart-beta
    title "tomasz-pawlaczyk/ML-course-project 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-02 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `2c7b3ef3872b` · [字段定义](../../DATASET.md)*
