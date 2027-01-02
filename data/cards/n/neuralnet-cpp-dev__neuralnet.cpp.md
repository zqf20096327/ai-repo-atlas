# neuralnet-cpp-dev/neuralnet.cpp

⭐ 18 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/neuralnet-cpp-dev/neuralnet.cpp) · 个人维护

**从零实现的 C++26 神经网络库，CPU/Vulkan 双后端训练推理**

从零实现的 C++26 神经网络库，覆盖 MLP 到 GPT 的训练与推理全流程。消费面为 header-only 抽象层加 CPU/Vulkan 双引擎 .so，可嵌入用户工程；含 BPE 分词器、表达式 DSL、运行期 JIT kernel 生成与 f16 混合精度，支持 PPO/GRPO 等 RL 训练。README 明确边界：不做分布式训练、无 Python 包、不兼容 ONNX/checkpoint、GPU 只走 Vulkan 不做 CUDA/Metal。构建需 GNU 驱动 Clang（GCC/cl.exe 无法构建）、CMake≥3.30 与 Ninja。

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

- CPU 与 Vulkan GPU 双后端，同一套模型代码切换
- 运行期 JIT 算子生成（.nnk 缓存）与 f16 混合精度
- 训练+推理闭环：MLP/CNN/ViT/Transformer/GPT，含 SGD/Adam/AdamW/Muon 优化器与 RL（PPO/GRPO）
- header-only 抽象层 + 双引擎 .so，FetchContent 接入

## 适用场景

- 想从源码逐层理解神经网络框架底层机制
- 在嵌入式或微型 AI 服务中嵌入训练推理能力
- 在无 CUDA 环境下用 Vulkan GPU 训练小型模型

## 场景标签

`模型训练` `推理引擎` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: **从零实现的 C++26 神经网络库**——不依赖 PyTorch/CUDA，CPU 与 Vulkan GPU 双后端，
> L62: |**训练 + 推理闭环**|MLP / CNN / ViT / Transformer / GPT；优化器目录由 `nn::optimizer_names()` 提供（真源 = `kOptimizerTable`，含 SGD /
> L96: |编译器|**GNU 驱动 Clang**（C++26）。`src/` 全量走 C++ 模块（`--precompile` + `-fmodule-file`），**GCC / cl.exe / clang-cl 无法构建本仓**

## 星数曲线

```mermaid
xychart-beta
    title "neuralnet-cpp-dev/neuralnet.cpp 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-24", "2027-01-02"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-03 16 → 2027-01-02 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `0fca89205008` · [字段定义](../../DATASET.md)*
