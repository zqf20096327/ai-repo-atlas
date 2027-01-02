# pykeio/ort

⭐ 2,679 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/pykeio/ort) · [官网](https://ort.pyke.io/) · 组织维护

**在 Rust 中对 ONNX 模型执行硬件加速 ML 推理**

基于已停止维护的 onnxruntime-rs crate 开发，主要作为 Microsoft ONNX Runtime 库的 Rust 封装，并支持其他纯 Rust 运行时。提供对 ONNX 格式机器学习模型的硬件加速推理接口，支持部署 PyTorch/TensorFlow/Keras/scikit-learn/PaddlePaddle 训练的模型到设备端或数据中心。通过文档指南、API 参考、示例和 Discord/GitHub Discussions 提供支持，采用 OpenCollective 接受赞助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX 模型的硬件加速推理 Rust 接口
- 作为 Microsoft ONNX Runtime 的封装，另支持纯 Rust 运行时
- 支持部署 PyTorch/TensorFlow/Keras/scikit-learn/PaddlePaddle 模型
- 多个 FOSS 项目（TEI、Magika、FastEmbed-rs 等）在其上构建推理功能

## 适用场景

- 在 Rust 应用中运行 ONNX 格式的模型推理
- 在设备端或数据中心部署多框架训练的模型
- 为 OCR、嵌入、语音识别等任务构建本地推理能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: `ort` is a Rust interface for performing hardware-accelerated inference on machine learning models in the Open Neura
> L7: Based on the now-inactive `onnxruntime-rs` crate, `ort` is primarily a wrapper for Microsoft's ONNX Runtime library,

## 星数曲线

```mermaid
xychart-beta
    title "pykeio/ort 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2639 --> 2682
    line [2642, 2644, 2645, 2648, 2650, 2652, 2656, 2657, 2658, 2659, 2660, 2661, 2664, 2666, 2667, 2668, 2671, 2672, 2675, 2678, 2679, 2679]
```

2026-12-04 2,642 → 2027-01-02 2,679（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cb47d3fd400d` · [字段定义](../../DATASET.md)*
