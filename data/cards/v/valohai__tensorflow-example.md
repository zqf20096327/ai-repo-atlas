# valohai/tensorflow-example

⭐ 20 · Python · 推送 2026-12-01 · [GitHub](https://github.com/valohai/tensorflow-example) · [官网](https://valohai.com/) · 组织维护

**Valohai MLOps 平台的 TensorFlow 手写数字识别示例**

作为 Valohai MLOps 平台的示例仓库，基于 TensorFlow 官方示例实现手写数字检测，演示包含预处理、训练、批量推理、预测比较、在线推理部署五个步骤的完整机器学习流水线。可在 Valohai 平台运行四种流水线（基础训练、三路并行训练、带人工审批块的部署流水线、节点复用的'broken'流水线），支持通过 Web 应用或 valohai-cli 命令行运行，也可本地按顺序执行各步骤（需 Python 3.12+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 演示五步机器学习流水线：预处理→训练→批量推理→预测比较→在线部署
- 四种流水线示例，含并行训练与人工审批块
- 支持 Web 平台、valohai-cli 命令行、本地三种运行方式

## 适用场景

- 按 Valohai 学习路径上手平台操作
- 参考流水线编排（并行训练、人工审批、节点复用）搭建自己的训练流程
- 在本地按步骤运行 TensorFlow 训练与推理

## 场景标签

`MLOps` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository serves as an example for the [Valohai MLOps platform][vh]. It implements handwritten digit detection
> L7: The project demonstrates a complete machine learning pipeline consisting of five distinct steps:

## 星数曲线

```mermaid
xychart-beta
    title "valohai/tensorflow-example 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f3fbf6c164f8` · [字段定义](../../DATASET.md)*
