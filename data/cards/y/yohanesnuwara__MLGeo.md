# yohanesnuwara/MLGeo

⭐ 94 · Lasso · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yohanesnuwara/MLGeo) · 个人维护

**地球科学场景的机器学习个人探索笔记本集**

作者将机器学习引入地球科学用例的探索性仓库，以 Jupyter 笔记本形式组织。内容包括：用 LLM 手工读取并编辑神经网络权重（不经过梯度下降）进行 DT 测井预测的实验，实验采用 Volve 油田公开数据集、预注册的盲井评估规则；以及用 Scikit-Learn 六种回归器预测缺失 P-sonic 测井、从钻井数据预测岩性等工作流，预测结果以 CSV 输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 手工编辑权重的 weight space programming 实验，含预注册盲井评估
- 基于 Equinor 公开的 Volve 油田数据集
- Scikit-Learn 六种回归器测井预测与超参调优
- Yeo-Johnson 变换与 One-Class SVM 去离群点的预处理流程

## 适用场景

- 学习测井曲线预测的建模流程
- 参考 LLM 编辑神经网络权重的实验设计
- 复用 Volve 公开数据做地球科学机器学习练习

## 场景标签

 · 领域:地球科学/科研探索

## 证据(README 行号)

> L3: This repository is my exploration on bringing machine learning to geoscience use cases. One of the datasets is Volve
> L5: ## Can an LLM modify weights of neural network for DT log prediction? (folder)
> L42: The full lab notebook, with every pass, rejected edit and caveat, is in

## 星数曲线

```mermaid
xychart-beta
    title "yohanesnuwara/MLGeo 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-24"]
    y-axis "stars" 92 --> 95
    line [93, 94, 94]
```

2026-12-09 93 → 2026-12-24 94（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `46ddf7291a2e` · [字段定义](../../DATASET.md)*
