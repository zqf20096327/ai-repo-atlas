# mikeoliphant/NeuralAudio

⭐ 156 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mikeoliphant/NeuralAudio) · 个人维护

**C++ 库：在实时音频应用中运行 NAM 等神经网络音频模型**

面向推理（播放）场景的 C++ 库，读取 NAM WaveNet/LSTM 及 RTNeural keras 模型文件，在实时音频应用中逐样本处理音频并输出模型推理结果。内置针对多种 A1/A2 静态架构的优化实现，不支持的架构回退到动态实现或 NAM Core/RTNeural。提供模型加载器 API、缓冲区上限设置、输入输出电平校准、质量缩放、过采样率调整与元数据读取。通过 CMake 从源码构建，需自行配置优化编译参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NAM WaveNet 与 LSTM（A1/A2）及 RTNeural keras（LSTM/GRU）模型
- 内置多种优化静态架构实现，不支持的架构动态回退
- 提供质量缩放（性能与质量权衡）与过采样率支持
- 模型加载器 API 支持指定内部/NAM Core/RTNeural 实现路径

## 适用场景

- 在吉他音频应用中实时加载并播放 NAM 音箱模型
- 为音频插件或宿主程序集成神经网络模型推理
- 在树莓派等设备上运行音频网络模型并调优性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: NeuralAudio is a C++ library designed to make it easy to use neural network machine learning models (ie: guitar ampl
> L7: This library is for inference (playback). If you are interested in optimized NAM *training*, see nam-cpu-trainer.

## 星数曲线

```mermaid
xychart-beta
    title "mikeoliphant/NeuralAudio 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 150 --> 157
    line [151, 152, 153, 152, 153, 155, 156, 156]
```

2026-11-21 151 → 2026-12-20 156（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `164beb3a7154` · [字段定义](../../DATASET.md)*
