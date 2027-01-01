# i-anasop/prior

⭐ 6 · Jupyter Notebook · MIT · 推送 2026-12-31 · [GitHub](https://github.com/i-anasop/prior) · [官网](https://i-anasop.github.io/prior/) · 组织维护

**可解释学生流失概率估算器：贝叶斯模型+浏览器端问答应用**

基于真实辍学数据集（4,424 名学生）训练的 Naive Bayes 分类器，输入 11 个问题输出 Dropout/Enrolled/Graduate 三种结果概率，并逐项解释每个答案对估算的影响。项目分两部分：Jupyter notebook 从零构建模型（含拉普拉斯平滑、TAN 贝叶斯网络扩展、混淆矩阵与公平性检查）；单文件 HTML 网页应用将模型表嵌入浏览器运行，无后端。含模型卡片、与逻辑回归的对比指标及负责任使用声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个估算结果附带完整解释：各答案的得分与精确计算过程
- 训练模型表嵌入单个 HTML 文件，算术在浏览器中运行，无后端
- notebook 覆盖概率基础、Laplace 平滑、TAN 贝叶斯网络与误差分析
- 按性别、奖学金、年龄做公平性检查

## 适用场景

- 高校预警可能辍学的学生并解释依据
- 作为 KRR/机器学习课程项目学习朴素贝叶斯与贝叶斯网络
- 在浏览器中演示贝斯规则的交互式教学

## 场景标签

 · 领域:教育/机器学习

## 证据(README 行号)

> L5: **Explainable student outcome estimator built on Naive Bayes**
> L17: Institutions need to spot students who may drop out early, and they need to understand why. A black box score is ha
> L22: - **A web app** that runs the trained model in the browser as a short conversation, then explains the result in pla

## 星数曲线

```mermaid
xychart-beta
    title "i-anasop/prior 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-19 5 → 2027-01-01 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1b16aafd8d8c` · [字段定义](../../DATASET.md)*
