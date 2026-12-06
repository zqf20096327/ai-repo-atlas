# birdnet-team/birdnet

⭐ 173 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/birdnet-team/birdnet) · [官网](https://birdnet-team.github.io/birdnet/) · 组织维护

**给生态/生物声学研究者的鸟声物种识别 Python 库**

基于 BirdNET 模型的 Python 库，从音频记录中提取分类得分与嵌入，并按地点和时间预测物种出现概率（V2.4/V3.0 模型）。支持 BirdNET-Analyzer 训练的自定义分类器与 Perch V2 模型，提供 ONNX Runtime、LiteRT、TensorFlow、PyTorch 多后端，CPU/GPU 执行，多进程批处理，多种音频输入与结果导出格式，模型自动下载并可离线运行。面向生物声学项目的生态数据分析工作流；README 注明功能不含 BirdNET-Analyzer 全部特性，且项目处于活跃开发中、接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 识别 6,522（V2.4）/11,725（V3.0）类声音得分与嵌入提取
- 按地点和时间预测物种出现，V3.0 覆盖 14,082 个物种
- 多后端（ONNX/LiteRT/TensorFlow/PyTorch）与 CPU/GPU 支持
- 支持 BirdNET-Analyzer 自定义分类器加载与离线使用

## 适用场景

- 对野外录音批量识别鸟类物种
- 按观测地点和时间预测可能出现的物种
- 加载自定义训练的声学分类器做区域物种监测
- 在边缘设备或计算集群上大规模处理生物声学数据

## 场景标签

 · 领域:生态/生物声学数据分析

## 证据(README 行号)

> L10: A Python library for identifying bird species by their sounds.
> L12: The library is geared towards providing a robust workflow for ecological data analysis in bioacoustic projects. Whi
> L21: * 🐦 Extract **classification scores and embeddings** from audio recordings — 6,522 classes (V2.4) or 11,725 classes

## 星数曲线

```mermaid
xychart-beta
    title "birdnet-team/birdnet 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 162 --> 174
    line [163, 167, 168, 170, 171, 172, 173, 173]
```

2026-11-06 163 → 2026-12-06 173（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5b4817fa139c` · [字段定义](../../DATASET.md)*
