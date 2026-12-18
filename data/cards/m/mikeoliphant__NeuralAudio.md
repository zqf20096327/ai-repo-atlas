# mikeoliphant/NeuralAudio

⭐ 156 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mikeoliphant/NeuralAudio) · 个人维护

**给实时音频应用加载运行 NAM 等神经网络放大器模型的 C++ 库**

面向实时音频应用的 C++ 库，用于加载和运行神经网络机器学习模型（如吉他放大器 captures/profiles）。内部实现针对 NAM WaveNet 与 LSTM 的多种静态架构做了优化，不支持的架构回退到动态实现或 NAM Core / RTNeural 库；支持模型质量缩放、过采样率适配、输入输出电平校准与元数据读取。通过 CMake 从源码构建，编译优化与目标 CPU 向量化由使用者自行配置。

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

- 支持 NAM WaveNet（A1/A2 多架构）与 LSTM 模型的加载与实时处理
- 不支持的架构回退到动态实现或 NAM Core / RTNeural
- 模型质量缩放因子可在性能与质量之间调整
- 提供输入/输出电平校准与过采样率适配接口

## 适用场景

- 在实时音频应用中加载吉他放大器捕获模型
- 按目标 CPU 架构优化运行 NAM WaveNet/LSTM 模型
- 在性能受限设备上通过质量缩放调整模型开销

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: NeuralAudio is a C++ library designed to make it easy to use neural network machine learning models (ie: guitar ampl
> L13: - Neural Amp Modeler (NAM) WaveNet and LSTM models, A1 and A2 support
> L41: model->Process(pointerToFloatInputData, pointerToFloatOutputData, int numSamples);

## 星数曲线

```mermaid
xychart-beta
    title "mikeoliphant/NeuralAudio 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 150 --> 156
    line [151, 152, 153, 152, 153, 155, 155]
```

2026-11-19 151 → 2026-12-18 155（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8ae85ef33885` · [字段定义](../../DATASET.md)*
