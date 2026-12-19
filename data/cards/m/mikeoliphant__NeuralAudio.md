# mikeoliphant/NeuralAudio

⭐ 156 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mikeoliphant/NeuralAudio) · 个人维护

**给实时音频应用加载运行神经音箱建模的 C++ 库**

NeuralAudio 是一个 C++ 库，用于在实时音频应用中加载和运行神经网络音频模型，重点支持 Neural Amp Modeler（NAM）的 WaveNet 与 LSTM 架构（A1/A2），以及 RTNeural keras 模型（LSTM、GRU）。提供模型加载器 API、缓冲区上限设置、输入输出电平校准、质量缩放、过采样与元数据读取等接口；不被内部静态实现支持的模型回退到动态实现或 NAM Core/RTNeural。性能依赖使用者自行配置编译优化参数，通过 CMake 从源码构建。面向需要在音频应用中集成 NAM 类模型的开发者。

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

- 支持 NAM WaveNet/LSTM（A1/A2）与 RTNeural keras 模型，多级回退加载策略
- 质量缩放因子可在性能与音质间调整（0.0-1.0）
- WaveNet 过采样支持外部采样率为模型采样率偶数倍
- 提供 ModelTest 等性能/精度测试工具（BUILD_UTILS）

## 适用场景

- 在实时音频应用中加载 NAM 吉他音箱模型
- 按目标 CPU 架构优化神经网络音频模型的运行性能
- 读取模型元数据与感受野大小做应用层处理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: NeuralAudio is a C++ library designed to make it easy to use neural network machine learning models (ie: guitar ampl
> L13: - Neural Amp Modeler (NAM) WaveNet and LSTM models, A1 and A2 support

## 星数曲线

```mermaid
xychart-beta
    title "mikeoliphant/NeuralAudio 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 150 --> 157
    line [151, 152, 153, 152, 153, 155, 156]
```

2026-11-20 151 → 2026-12-19 156（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c242d9a7015f` · [字段定义](../../DATASET.md)*
