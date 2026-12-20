# Xinyu-Lv/ONNX-Visual-Lab

⭐ 5 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Xinyu-Lv/ONNX-Visual-Lab) · 个人维护 · 中文 README

**本地可视化实验室：交互学习 ONNX 算子与计算图**

面向学习者的本地离线可视化工具：提供 165/227 个 ONNX 标准算子的逐步交互动画（可编辑张量形状、数值、属性并实时校验），并集成离线 Netron v9.4.0 计算图浏览器，支持拖载本地 .onnx 模型、节点搜索、图-实验室双向联动（真实节点信息/教学模式/公式与 NumPy/PyTorch/C++ 参考代码）。100% 本地运行，零遥测。仅 Linux 官方支持（Windows 计划中，macOS 未测试），需 Python 3.10+ 与 Node.js 18+ 构建前端。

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

- 165 个 ONNX 算子的交互动画执行与双向输入/输出坐标追踪
- 离线集成 Netron 计算图浏览器（全图/邻域模式、模糊搜索）
- 图节点联动教学面板：KaTeX 公式、形状推导、多语言参考实现
- 无损双语 UI（英文/简体中文）热切换

## 适用场景

- 可视化理解 Conv、Reshape、Attention 等 ONNX 算子的逐步计算过程
- 离线浏览与分析本地 .onnx 模型的计算图结构与内存估计
- 教学中演示张量变换（Reshape vs Transpose 等）并做形状校验实验

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  An interactive local visualization lab for ONNX operators, tensor computation, and computation graph exploration.
> L14: **ONNX Visual Lab** combines a **step-by-step interactive operator laboratory** with an **offline Netron-powered ON
> L16: Instead of only inspecting static graphs or reading mathematical specs, you can open any local `.onnx` model, click

## 星数曲线

```mermaid
xychart-beta
    title "Xinyu-Lv/ONNX-Visual-Lab 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2026-12-20 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d2371e0ee9e9` · [字段定义](../../DATASET.md)*
