# harshtikuu/Abnormal_Event_Detection

⭐ 183 · Python · 推送 2026-12-16 · [GitHub](https://github.com/harshtikuu/Abnormal_Event_Detection) · 个人维护

**对监控视频做异常事件检测的时空自编码器实现**

按 Chong & Tay 论文（arXiv:1701.01546）实现监控视频异常事件检测：时空卷积自编码器由两层 Conv2D 空间编码器、三层 ConvLSTM2D 时序层与反卷积解码器组成，基于重建误差与正则分数判定异常帧。使用多后端 Keras 3（TensorFlow/JAX/PyTorch），面向需要训练和部署视频异常检测模型的使用者。提供预处理、训练、评估与实时网络摄像头推理脚本，通过 requirements.txt 或 pip 安装，Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现论文 arXiv:1701.01546 的时空卷积自编码器架构
- Keras 3 多后端：TensorFlow/JAX/PyTorch 可运行时切换
- 帧读取直接经 OpenCV 完成，无需外部 ffmpeg 二进制
- 支持网络摄像头/视频流的实时推理与无 GUI headless 模式

## 适用场景

- 在监控视频上训练并检测异常事件
- 对网络摄像头实时视频流做异常帧评分
- 在 CUHK Avenue、UCSD Pedestrian 等基准数据集上复现实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Abnormal event detection in surveillance videos using a **Spatiotemporal Convolutional Autoencoder**, implementing t
> L5: > **Abnormal Event Detection in Videos using Spatiotemporal Autoencoder**
> L10: Written with **multi-backend Keras 3** (`keras >= 3.0`, compatible with TensorFlow, JAX, and PyTorch backends) usin

## 星数曲线

```mermaid
xychart-beta
    title "harshtikuu/Abnormal_Event_Detection 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 182 --> 184
    line [183, 183]
```

2026-12-18 183 → 2026-12-24 183（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fe2fdd7dae38` · [字段定义](../../DATASET.md)*
