# duyu09/Powerload-Classification-and-Prediction-System

⭐ 32 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/duyu09/Powerload-Classification-and-Prediction-System) · 组织维护 · 中文 README

**面向家庭/小微企业的非侵入式电力负载分类与短期预测系统**

由齐鲁工业大学团队开发的电力负载分类与预测系统，通过非侵入式监测识别在用电器（21 种组合）并预测未来 20 分钟用电曲线。模型为级联结构：FNN 做分类/分解，Transformer 做时序预测，训练数据 200 万分钟（未开源）。架构含电表边缘设备、C++17 单 Reactor 后端（可换 Flask 替代）、RabbitMQ/HTTP 两种通信方式及微信小程序客户端。数据集不开源，系统面向竞赛与演示场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FNN 分类 + Transformer 预测的级联模型（21 种电器组合）
- C++17 单 Reactor 多线程后端，另有功能等价的 Flask 后端
- 支持 HTTP 与 RabbitMQ 两种后端-AI 通信方式
- 微信小程序客户端，ECharts 波形可视化

## 适用场景

- 家庭实时查看各电器运行状态与过去 50 分钟用电量
- 小微企业在阶梯电价下规划短期用电
- 非侵入式电力监测的技术演示与教学参考

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Empowering energy conservation and emission reduction through the digital econo
> L26: - **AI Model:** A cascaded model structure divides the task into two sequential modules: classification/decompositi
> L40:  *Model Design:* A **Fully Connected Neural Network (FNN)** takes the feature vector for each window as input and o

## 星数曲线

```mermaid
xychart-beta
    title "duyu09/Powerload-Classification-and-Prediction-System 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-10-18 31 → 2026-12-24 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `de88f01109e3` · [字段定义](../../DATASET.md)*
