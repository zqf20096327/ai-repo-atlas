# youssefkaroud/heart-disease-kernel-vs-logistic

⭐ 5 · Jupyter Notebook · MIT · 推送 2026-12-09 · [GitHub](https://github.com/youssefkaroud/heart-disease-kernel-vs-logistic) · 组织维护

**心脏病数据上核方法与逻辑回归的对比研究笔记本**

突尼斯 Jendouba 大学 ISIKEF 的三人小组课程项目：在 UCI Heart Disease 数据集（4 个中心、920 名患者、13 个预测变量）上比较回归（线性/KRR/Nadaraya-Watson）与分类（逻辑回归/Nystroem 核逻辑/SVM）两类建模路径，得出数据清洗会显著损害核分类器的阴性结果。协议包含单次 80/20 分层切分、防泄漏 Pipeline、十折配对 Wilcoxon 检验与核几何诊断。提供 62 格 Jupyter 笔记本、15 页报告与 14 页幻灯，运行约几分钟并自动重写 figures/ 与 results/。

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

- 6 个模型在完全相同的十折划分上配对比较，附 Wilcoxon 显著性检验
- 防泄漏协议：预处理封装在 Pipeline 内、逐折拟合
- 核几何诊断：用有效邻居数解释 RBF 核为何退化为线性
- 笔记本全程可复现，所有数值由代码导出至 results/

## 适用场景

- 学习如何设计无泄漏的模型对比实验协议
- 复现核方法与线性基线在表格医疗数据上的对照分析
- 教学场景中展示阴性结果的统计学论证方式

## 场景标签

 · 领域:机器学习/科研复现

## 证据(README 行号)

> L5: Projet de Machine Learning — **ISIKEF, Université de Jendouba**, L3 Génie Logiciel, groupe D
> L79: heart_disease_kernel_vs_logistic.ipynb   le carnet, 62 cellules, exécuté de bout en bout (0 erreur)

## 星数曲线

```mermaid
xychart-beta
    title "youssefkaroud/heart-disease-kernel-vs-logistic 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-06 3 → 2026-12-29 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c80a34e9e2c0` · [字段定义](../../DATASET.md)*
