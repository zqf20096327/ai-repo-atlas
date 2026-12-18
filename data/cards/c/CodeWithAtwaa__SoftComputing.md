# CodeWithAtwaa/SoftComputing

⭐ 4 · Python · 推送 2026-12-13 · [GitHub](https://github.com/CodeWithAtwaa/SoftComputing) · 组织维护

**用五种元启发式算法为岭回归调参的课程实验项目**

课程实验仓库：以 California Housing 回归数据集为任务，用 MEALPY 框架中的五种元启发式优化器（CDO/EVO/FLA/RIME/ESO）搜索岭回归的正则化参数 alpha，统一搜索空间与适应度函数（验证集 RMSE），每算法独立运行 30 次，输出收敛曲线、描述统计、Wilcoxon 配对检验（Holm 校正）与测试集指标 CSV/图像文件。通过 git clone、venv 与 requirements.txt 安装运行。仓库由扎加齐格大学计算机与信息学院学生团队维护，README 含算法发表年份待核实的提示。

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

- 五种 MEALPY 元启发式优化器统一设置下对比调参 alpha
- 30 次独立运行记录收敛历史并生成统计 CSV 与收敛图
- Wilcoxon 配对检验加 Holm 校正的统计分析流程
- 训练/验证/测试固定划分，测试集仅用于最终评估

## 适用场景

- 复现元启发式算法调机器学习超参数的实验
- 学习优化器对比与统计显著性检验的实验流程
- 作为软计算课程的参考实验项目

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L16: This project investigates the use of recent metaheuristic optimization algorithms to tune a machine learning model 
> L18: The experiments use the **California Housing** dataset and **Ridge Regression** as the predictive model. Five optim

## 星数曲线

```mermaid
xychart-beta
    title "CodeWithAtwaa/SoftComputing 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-18 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d18698b16af6` · [字段定义](../../DATASET.md)*
