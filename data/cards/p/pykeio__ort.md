# pykeio/ort

⭐ 2,672 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/pykeio/ort) · [官网](https://ort.pyke.io/) · 组织维护

**Rust 的 ONNX Runtime 封装库：运行与训练 ONNX 模型**

Rust 语言访问 ONNX Runtime 的接口库，支持对 ONNX 格式机器学习模型执行硬件加速的推理与训练，并可选用其他纯 Rust 运行时作为后端。项目基于已停止维护的 onnxruntime-rs crate，由 pykeio 团队维护，提供指南、API 参考与示例文档。README 列出 TEI、Magika、FastEmbed-rs 等多个使用该库的下游项目，覆盖嵌入、OCR、语音识别、目标检测等场景。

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

- 封装 Microsoft ONNX Runtime，支持硬件加速推理与训练
- 支持其他纯 Rust ONNX 运行时作为后端
- 可运行由 PyTorch/TensorFlow/Keras/scikit-learn/PaddlePaddle 导出的模型

## 适用场景

- 在 Rust 应用中部署 ONNX 模型的推理或训练
- 在设备端或数据中心运行深度学习模型
- 为嵌入、OCR、目标检测等 Rust 工具提供推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: `ort` is a Rust interface for performing hardware-accelerated inference & training on machine learning models in the
> L7: Based on the now-inactive `onnxruntime-rs` crate, `ort` is primarily a wrapper for Microsoft's ONNX Runtime library,

## 星数曲线

```mermaid
xychart-beta
    title "pykeio/ort 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2626 --> 2676
    line [2630, 2631, 2636, 2637, 2642, 2644, 2645, 2648, 2650, 2652, 2656, 2657, 2658, 2659, 2660, 2661, 2664, 2666, 2667, 2668, 2671, 2672]
```

2026-11-29 2,630 → 2026-12-28 2,672（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 high · 依据 README sha `5e61cf9efa51` · [字段定义](../../DATASET.md)*
