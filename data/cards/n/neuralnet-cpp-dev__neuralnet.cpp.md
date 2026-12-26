# neuralnet-cpp-dev/neuralnet.cpp

⭐ 18 · C++ · MIT · 推送 2026-11-28 · [GitHub](https://github.com/neuralnet-cpp-dev/neuralnet.cpp) · 个人维护 · 中文 README

**从零实现的 C++ 神经网络库，覆盖训练推理全流程**

C++26 从零实现的神经网络框架，不依赖 PyTorch/CUDA，提供 CPU 与 Vulkan GPU 双后端，覆盖 MLP/CNN/ViT/Transformer/GPT 的训练与推理，含 BPE 分词器、优化器目录（SGD/Adam/AdamW/Muon）、强化学习训练组合与 GUI。消费形态为 header-only 抽象层加双引擎 .so，可通过 FetchContent 嵌入 C++ 工程。限制：不做分布式训练、GPU 仅 Vulkan 后端、不兼容 ONNX/checkpoint 生态、需 GNU 驱动 Clang 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU 与 Vulkan GPU 双后端，同一模型代码可切换
- GPU 侧按结构 key 运行期现编 kernel 并落 .nnk 缓存
- MLP/CNN/ViT/Transformer/GPT 训练推理闭环，含 RL（PPO/GRPO 等）
- header-only 抽象层 + 双引擎 .so，可嵌入自有工程

## 适用场景

- 从源码逐层理解神经网络框架的底层实现
- 在嵌入式或微型服务中嵌入轻量推理引擎
- 在无 CUDA 环境用 Vulkan GPU 训练小型模型
- 跑通 MNIST 到 GPT 的训练推理完整流程

## 场景标签

`推理引擎` `强化学习` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: **从零实现的 C++26 神经网络库**——不依赖 PyTorch/CUDA，CPU 与 Vulkan GPU 双后端，
> L6: 覆盖 MLP 到 GPT 的训练与推理全流程；消费面 = **抽象层 header-only + 双引擎 .so**（CPU / Vulkan），可嵌进你自己的工程。

## 星数曲线

```mermaid
xychart-beta
    title "neuralnet-cpp-dev/neuralnet.cpp 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-24", "2026-12-26"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-27 16 → 2026-12-26 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `02617b826b0f` · [字段定义](../../DATASET.md)*
