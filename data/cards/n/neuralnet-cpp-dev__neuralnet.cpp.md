# neuralnet-cpp-dev/neuralnet.cpp

⭐ 18 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/neuralnet-cpp-dev/neuralnet.cpp) · 个人维护 · 中文 README

**从零实现的 C++26 神经网络库，覆盖训练到推理**

从零实现、不依赖 PyTorch/CUDA 的 C++26 神经网络库，支持 MLP/CNN/ViT/Transformer/GPT 的训练与推理，CPU 与 Vulkan GPU 双后端。消费面为 header-only 抽象层加双引擎动态库，可通过 FetchContent 嵌入其他工程；内置 BPE 分词器、运行期 JIT kernel 生成、RL 训练（PPO/GRPO 等）与浏览器控制台。限制：不做分布式训练、无 pip 包、不兼容 ONNX/checkpoint 生态、GPU 仅支持 Vulkan。适合想理解框架底层机制和嵌入式场景的用户。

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

- CPU/Vulkan GPU 双后端，同一模型代码可切换，GPU 侧运行期现编 kernel 并缓存
- 从零自研：计算引擎、表达式 DSL、BPE 分词器、训练循环全部自带源码与文档
- 覆盖 MLP/CNN/ViT/Transformer/GPT 的训练+推理闭环，含 PPO/GRPO 等强化学习支持
- header-only 抽象层 + 双引擎 .so，可经 FetchContent 嵌入自有工程

## 适用场景

- 从源码层面理解神经网络框架的训练与推理机制
- 在嵌入式或微型服务中部署轻量模型推理
- 在无 PyTorch/CUDA 的环境用 Vulkan GPU 训练小型模型
- 用 C++ API 编写自定义模型并集成到已有工程

## 场景标签

`强化学习` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **从零实现的 C++26 神经网络库**——不依赖 PyTorch/CUDA，CPU 与 Vulkan GPU 双后端，
> L58: |**训练 + 推理闭环**|MLP / CNN / ViT / Transformer / GPT；优化器目录由 `nn::optimizer_names()` 提供（真源 = `kOptimizerTable`，含 SGD /

## 星数曲线

```mermaid
xychart-beta
    title "neuralnet-cpp-dev/neuralnet.cpp 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-24", "2026-12-29"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-30 16 → 2026-12-29 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `df8d20747676` · [字段定义](../../DATASET.md)*
