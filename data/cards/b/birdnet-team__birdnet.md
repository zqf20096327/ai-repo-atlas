# birdnet-team/birdnet

⭐ 177 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/birdnet-team/birdnet) · [官网](https://birdnet-team.github.io/birdnet/) · 组织维护

**声学分析 Python 库：用 BirdNET 模型识别鸟类及动物声音**

在音频录音上运行 BirdNET 3.0/2.4 与 Perch v2 模型的 Python 库，输出鸟类、其他动物及声音的评分、检测结果与嵌入向量；地理模型按地点和周数预测预期物种。面向生物声学项目的批量分析，覆盖从小型设备到集群的部署。支持 CPU/GPU 执行、多进程与多 GPU 并行，模型运行时可选 ONNX Runtime、LiteRT、TensorFlow 与 PyTorch，结果输出为 NumPy/pandas/Arrow/CSV/Parquet。首次使用下载官方模型，缓存后可离线。GUI 与命令行工具在姊妹项目 BirdNET-Analyzer 中。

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

- 运行 BirdNET 3.0/2.4 与 Perch v2，输出评分与嵌入向量
- 地理模型按地点和周数预测预期物种
- ONNX Runtime/LiteRT/TensorFlow/PyTorch 四种模型运行时
- 支持批量分析、多 worker 进程与多 GPU 并行

## 适用场景

- 批量分析野外声学监测录音中的鸟类物种
- 生物声学研究项目在集群上处理大规模音频数据集
- 按地点和季节查询预期出现的鸟类物种列表
- 基于录音提取嵌入向量做后续分析

## 场景标签

 · 领域:生态/生物声学

## 证据(README 行号)

> L10: birdnet is a Python library that runs the BirdNET models and Perch v2 on audio
> L14: birdnet is built for batch analyses in bioacoustic projects, from a small device to a

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/birdnet 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 166 --> 178
    line [167, 168, 170, 171, 172, 173, 174, 175, 176, 177, 177]
```

2026-11-18 167 → 2026-12-17 177（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e31a65d525d4` · [字段定义](../../DATASET.md)*
