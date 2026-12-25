# mikeoliphant/NeuralAudio

⭐ 156 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mikeoliphant/NeuralAudio) · 个人维护

**C++ 神经音频模型推理库：实时加载运行 NAM 等模型**

面向实时音频应用的 C++ 推理库，用于加载并运行神经网络机器学习模型（如吉他音箱捕获/建模文件）。内部实现 NAM WaveNet 与 LSTM 的 A1/A2 静态优化架构，不支持的模型回退到动态实现或 NAM Core/RTNeural。提供模型加载器、缓冲区上限设置、输入输出电平校准、质量缩放（性能与音质折中）、过采样与元数据读取等 API，并附带 C 与 C# API。仅用于推理（播放），不含训练；需用户自行配置编译器优化标志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NAM WaveNet（A1 Standard/Lite/Feather/Nano、A2 Lite/Full）与多种 LSTM 静态架构
- 不支持的模型自动回退到动态实现、NAM Core 或 RTNeural
- 质量缩放因子在 0.0–1.0 之间权衡性能与音质
- 提供 C API 共享库及基于它的 C# API，自动选择 AVX2 版本

## 适用场景

- 在音频插件或宿主应用中实时加载吉他音箱建模文件
- 为不同平台编译带优化指令集的推理库
- 在有限算力设备上通过质量缩放调整模型开销

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: NeuralAudio is a C++ library designed to make it easy to use neural network machine learning models (ie: guitar ampl
> L7: This library is for inference (playback). If you are interested in optimized NAM *training*, see nam-cpu-trainer.
> L94: **NOTE:** Because of compile time and executable size considerations, only the internal, NAM Core and dynamic RTNeu

## 星数曲线

```mermaid
xychart-beta
    title "mikeoliphant/NeuralAudio 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 151 --> 157
    line [152, 153, 152, 153, 155, 156, 156]
```

2026-11-26 152 → 2026-12-25 156（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1c3f95caa5d6` · [字段定义](../../DATASET.md)*
