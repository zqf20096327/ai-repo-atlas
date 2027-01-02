# mllam/neural-lam

⭐ 326 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mllam/neural-lam) · [官网](https://kutt.to/mllam) · 组织维护

**面向研究者的区域有限域图神经网络天气预报模型库**

基于 PyTorch、PyTorch Lightning 与 PyG 构建的图神经网络天气预报研究软件，专注有限区域建模（LAM）。模型、图与数据三层组件保持独立、可互换，实现 Graph-LAM、Hi-LAM、Hi-LAM-Parallel、Graph-EFM 等架构，支持确定性与概率性（集合采样）预测。面向在自己数据上训练、评估或扩展 GNN LAM 模型的研究者与工程师，提供 PyPI 安装、命令行训练评估、文档教程与可复现论文分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种图神经架构：Graph-LAM、Hi-LAM、Hi-LAM-Parallel、Graph-EFM
- 模型/图/数据模块化可互换，确定性/概率性预测器分层设计
- 提供 DANRA 教程、Quickstart 与论文复现分支
- PyPI 安装，支持 CUDA 变体与可编辑安装

## 适用场景

- 在自己区域的气象数据上训练 GNN 天气预报模型
- 开展确定性或概率性集合预报的方法研究
- 复现 NeurIPS 2023 相关论文结果

## 场景标签

 · 领域:气象/机器学习科研

## 证据(README 行号)

> L5: Neural-LAM is a repository of graph-based neural weather prediction models for Limited Area Modeling (LAM).
> L6: Built on PyTorch, PyTorch Lightning, and PyG, it provides modular, swappable components for data, graphs, and models
> L8: It is aimed at researchers and engineers working on ML-based numerical weather prediction who want to train, evaluat

## 星数曲线

```mermaid
xychart-beta
    title "mllam/neural-lam 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 311 --> 326
    line [312, 313, 314, 315, 317, 318, 319, 321, 322, 323, 322, 325, 325]
```

2026-12-03 312 → 2027-01-02 325（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2ad260bb24f7` · [字段定义](../../DATASET.md)*
