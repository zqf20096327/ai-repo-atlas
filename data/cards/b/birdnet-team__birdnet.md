# birdnet-team/birdnet

⭐ 178 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/birdnet-team/birdnet) · [官网](https://birdnet-team.github.io/birdnet/) · 组织维护

**生物声学研究者的鸟类声纹识别 Python 库**

birdnet 是运行 BirdNET 与 Perch v2 模型的 Python 库，对音频录音打分识别鸟类、其他动物及其他声音，并提取嵌入向量；geo 模型可按地点与周数预测预期物种。面向生物声学项目的批量分析，覆盖从小型设备到集群。支持 CPU/GPU 执行、多进程与多 GPU、ONNX Runtime/LiteRT/TensorFlow/PyTorch 运行时，结果可输出为 NumPy/pandas/Arrow/CSV/Parquet。需 Python 3.11+，模型首次使用时下载，缓存后可离线运行。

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

- BirdNET 3.0/2.4 与 Perch v2 的打分与嵌入提取
- geo 模型按地点和周数预测预期物种
- CPU 与 GPU 执行，多工作进程与多 GPU 并行
- 官方模型首次使用自动下载，缓存后离线可用

## 适用场景

- 批量分析野外录音中的鸟类物种
- 按地点与季节预测可能出现的鸟类物种
- 在集群或小型设备上部署声学监测分析
- 为 BirdNET-Analyzer 训练的自定义分类器做推理

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: birdnet is a Python library that runs the BirdNET models and Perch v2 on audio
> L14: birdnet is built for batch analyses in bioacoustic projects, from a small device to a
> L26: * Scores and embeddings for audio files and NumPy arrays, with BirdNET 3.0, BirdNET 2.4

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/birdnet 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 166 --> 179
    line [167, 168, 170, 171, 172, 173, 174, 175, 176, 177, 178, 178]
```

2026-11-24 167 → 2026-12-23 178（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6cc98dacc4fa` · [字段定义](../../DATASET.md)*
