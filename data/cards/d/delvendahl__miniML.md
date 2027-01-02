# delvendahl/miniML

⭐ 32 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/delvendahl/miniML) · [官网](https://delvendahl.github.io/miniML/) · 组织维护

**神经科学家：深度学习检测突触事件的一维时序工具**

基于 CNN-LSTM 架构的深度学习工具，用于在一维时间序列（膜片钳等电生理记录）中检测突触事件；网络使用小脑苔藓纤维-颗粒细胞 mEPSC 大数据集训练，仓库提供预训练模型、推理代码、GUI 与示例数据。支持读取 HEKA .dat、Axon .abf、H5 文件，检测后计算事件的描述性统计并支持绘图与 h5/csv 结果保存。要求 Python 3.11，GPU 推理需 CUDA 或 tensorflow-metal。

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

- CNN-LSTM 模型检测 1D 时序中的突触事件（mEPSC 等）
- 提供预训练模型、迁移学习/全量训练的 Kaggle 笔记本
- GUI 支持预处理、推理、事件审删与结果保存
- 支持 HEKA .dat / Axon .abf / HDF .h5 文件读取

## 适用场景

- 自动检测 mEPSC 等 miniature 突触事件记录
- 批量电生理记录的事件统计与描述性分析
- 用社区共享模型迁移到其他突触事件检测场景

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: miniML is a deep-learning-based tool to detect synaptic events in 1d time-series data. It uses a CNN-LSTM network a
> L15: In this repository, we provide documentation, pre-trained models, and Python code to run model inference on recorde

## 星数曲线

```mermaid
xychart-beta
    title "delvendahl/miniML 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-03 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b1152986ecc4` · [字段定义](../../DATASET.md)*
