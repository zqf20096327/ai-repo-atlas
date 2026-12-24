# mattn/tensai

⭐ 125 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mattn/tensai) · [官网](https://mattn.github.io/tensai/) · 个人维护

**纯 Go 实现的小型机器学习框架，含 SIMD 与推理能力**

用纯 Go 实现的机器学习框架，覆盖前向传播、反向传播与优化器，默认构建无外部依赖。提供矩阵/张量运算、autograd 引擎、Sequential 与图模式训练、CNN/RNN/LSTM/注意力层，以及 AVX2/NEON SIMD 内核与实验性 WebGPU 后端。同时内置 safetensors/GGUF 读取、TFLite/ONNX 导出、HF tokenizer 加载，可端到端运行图像生成、音频理解与文本嵌入任务。文档提供英文与日文版本，面向学习与实验用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Go 实现，默认构建无外部依赖，AVX2/NEON SIMD 内核
- 支持 safetensors/GGUF 读取与 TFLite/ONNX 导出
- 端到端运行 Qwen-Image 图像生成与 Qwen2-Audio 音频理解
- int8/int4 权重量化与实验性 WebGPU 后端

## 适用场景

- 在 Go 项目里直接训练和推理神经网络而无需 cgo
- 读取已发布的 GGUF/safetensors 权重做本地推理
- 导出 TFLite/ONNX 格式部署到其他运行时

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # tensai - a tiny machine-learning framework in Go
> L7: `tensai` is a small machine-learning framework for learning and experiments. It implements forward passes, backpropa
> L20: - **Image generation** - `tensai image "a calico cat asleep on a stack of books"` runs Qwen-Image-2.1 end to end in

## 星数曲线

```mermaid
xychart-beta
    title "mattn/tensai 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 119 --> 126
    line [120, 121, 122, 123, 124, 125, 125]
```

2026-11-25 120 → 2026-12-24 125（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2cd817b86fc8` · [字段定义](../../DATASET.md)*
