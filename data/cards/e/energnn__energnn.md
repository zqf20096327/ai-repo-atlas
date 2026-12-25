# energnn/energnn

⭐ 37 · Python · MPL-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/energnn/energnn) · [官网](https://energnn.readthedocs.io) · 组织维护

**面向真实能源网络的图神经网络 Python 库**

基于 JAX 与 Flax 构建的图神经网络库，针对真实能源网络与大型复杂工业基础设施设计。提供超异构多重图（H2MG）数据表示、对结构变化（停运、重构等）稳健的 GNN 实现，以及将 GNN 应用于优化、仿真等自定义场景的接口。通过 PyPI 安装，支持 GPU 扩展依赖，附快速入门示例与研讨会教学材料；可视化模块为实验性功能，API 可能随时变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Hyper Heterogeneous Multi Graph（H2MG）数据表示
- GNN 实现对停运、重构等网络结构变化保持稳健
- 提供将 GNN 应用于优化、仿真等场景的通用接口
- 附电压控制用例（1354 节点 PEGASE 网络）的研讨会视频、幻灯片与笔记本

## 适用场景

- 对电网等能源网络做图神经网络建模与训练
- 为电力系统优化/仿真问题定义自定义 GNN 用例
- 处理存在停运与重构导致结构变化的工业网络数据

## 场景标签

 · 领域:能源/科学机器学习

## 证据(README 行号)

> L11: A Graph Neural Network library based on JAX and Flax, specifically
> L17: - A **Graph Neural Network** (GNN) library robust to structure variations (outages, reconfigurations, etc.).
> L49: This example shows how to train a small GNN to solve a linear system (DC Power Flow) modeled as a graph.

## 星数曲线

```mermaid
xychart-beta
    title "energnn/energnn 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-04", "2026-12-23", "2026-12-25"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-26 34 → 2026-12-25 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `038faa4aca00` · [字段定义](../../DATASET.md)*
