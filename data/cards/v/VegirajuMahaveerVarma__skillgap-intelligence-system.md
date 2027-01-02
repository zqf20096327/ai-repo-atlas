# VegirajuMahaveerVarma/skillgap-intelligence-system

⭐ 42 · HTML · 推送 2026-12-07 · [GitHub](https://github.com/VegirajuMahaveerVarma/skillgap-intelligence-system) · 个人维护

**为学生分析技能差距并生成学习路线图**

全栈 Web 应用：后端 Flask + SQLite，前端 React/TypeScript，内置 scikit-learn DecisionTreeClassifier 模型。用户注册登录后从 95 项技能中多选，系统基于数据集特征（岗位频率、趋势分、增长率、薪资分等）预测每项技能的需求等级（High/Medium/Low），计算技能得分并输出图表仪表盘与 1–6 个月三阶段学习路线图。后端离线时前端以客户端 JS ML 回退到演示模式；模型测试集准确率约 68%。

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

- DecisionTreeClassifier 预测 95 项技能的 High/Medium/Low 需求等级
- 仪表盘含技能得分、柱状图、雷达图与缺失技能推荐
- 三阶段（1–6 个月）个性化学习路线图生成
- 前端可离线运行，客户端 JS ML 回退镜像 Python 逻辑

## 适用场景

- 评估自己与目标行业岗位的技能差距
- 按预测需求等级规划学习优先级
- 查看 1–6 个月的分阶段学习路线图

## 场景标签

 · 领域:教育/职业规划工具

## 证据(README 行号)

> L3: > A full-stack web application that uses Machine Learning to analyze the gap between a student's skills and industry
> L75: ## 🤖 Machine Learning
> L110: |🔍 Skill Details|Per-skill demand level predicted by Decision Tree|

## 星数曲线

```mermaid
xychart-beta
    title "VegirajuMahaveerVarma/skillgap-intelligence-system 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-31 42 → 2027-01-02 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `df46bd33a326` · [字段定义](../../DATASET.md)*
