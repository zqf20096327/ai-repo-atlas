# djthorpe/c-tensor

⭐ 12 · C · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/djthorpe/c-tensor) · [官网](https://ctensor.mutablelogic.com/) · 个人维护

**C 语言张量库：训练并运行神经网络，附学习示例**

以 C 语言实现的张量库，用于训练与推理神经网络：提供张量运算（广播、矩阵乘、卷积）、autograd 反向传播、惰性执行、多种损失与优化器，以及 linear/conv/embedding/RNN/transformer 等层；支持 LoRA 微调、BPE 分词、语法约束文本生成、GGUF 文件读写与 16/8/4 比特量化，macOS 上经 Metal 调用 GPU。仓库附带从 XOR 到 GPT-2 微调的一系列示例，全部在本地运行，配套学习资料发布在 ctensor.mutablelogic.com。构建需 CMake 3.20+ 与 C 编译器，部分示例需 curl 下载数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- autograd 反向传播、惰性执行与多种优化器（SGD/momentum/Adam）
- transformer/RNN/GRU 等层与 LoRA 微调、DPO 损失
- GGUF 文件读写（与 llama.cpp 格式一致）与 BPE 分词
- macOS Metal GPU 加速与 16/8/4 比特量化

## 适用场景

- 从 XOR 到 GPT-2 微调逐步学习神经网络原理
- 在本地训练并运行小型神经网络
- 用语法约束生成合法 JSON 等格式文本

## 场景标签

`微调` `推理引擎` `模型量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A small tensor library in C, for training neural networks and running them. It comes with examples to learn from, wh
> L7: - **Autograd:** gradients, worked out from the result back to the weights with the chain rule.
> L11: - **Layers:** linear, convolution, embedding, RNN, GRU and transformer, to build networks from (`tensor/nn.h`). A t

## 星数曲线

```mermaid
xychart-beta
    title "djthorpe/c-tensor 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-18 12 → 2026-12-24 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `200da2827d3d` · [字段定义](../../DATASET.md)*
