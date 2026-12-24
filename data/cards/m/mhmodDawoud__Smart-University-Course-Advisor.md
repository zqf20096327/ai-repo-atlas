# mhmodDawoud/Smart-University-Course-Advisor

⭐ 3 · Jupyter Notebook · 推送 2026-12-09 · [GitHub](https://github.com/mhmodDawoud/Smart-University-Course-Advisor) · 组织维护

**为学生推荐可选课程、生成无冲突课表并预测成绩的课程注册助手**

大学人工智能课程团队项目（10 人小组）：通过搜索、机器学习与优化三个组件组合工作——按先修课与学期开设情况筛选可修课程，用历史学业数据训练模型预测成绩（本地实验中 HistGradientBoosting 在 7,208 行留出集上评估），再以贪心算法在无冲突与学分上限约束下生成课表。提供 Streamlit 本地界面读取 CSV 数据，本地运行不上传云端。README 注明贪心调度不保证全局最优；数据为合成数据；项目状态清单全部未勾选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索+学习+优化三组件流水线：筛选课程、预测成绩、贪心排课
- HistGradientBoosting 模型在 7,208 行留出集上给出 MAE/RMSE/R² 及基线对比
- Streamlit 本地应用展示无冲突课表、预测绩点与累计 GPA
- 本地运行，不向云服务发送数据

## 适用场景

- 按先修课条件筛选本学期可修课程
- 自动生成无时间冲突且不超过学分上限的课表
- 基于历史数据预测各课程成绩与学期 GPA

## 场景标签

 · 领域:教育/智能选课

## 证据(README 行号)

> L13: **Smart University Course Advisor** automates it with three AI components working together:
> L32: 1. **Search** filters this term's sections to courses the student may take and checks prerequisites.
> L61: - src/app: Streamlit UI and orchestration across the core components.

## 星数曲线

```mermaid
xychart-beta
    title "mhmodDawoud/Smart-University-Course-Advisor 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `da1c329f26a5` · [字段定义](../../DATASET.md)*
