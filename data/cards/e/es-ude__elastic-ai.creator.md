# es-ude/elastic-ai.creator

⭐ 28 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/es-ude/elastic-ai.creator) · [官网](https://es-ude.github.io/elastic-ai.creator/) · 组织维护

**面向 FPGA 的量化神经网络设计与 HDL 生成库**

elasticAI.creator 是 Python 库，用于设计、训练并编译面向 FPGA 的神经网络：用 `elasticai.creator.nn` 的量化层（定点与纯整数）训练模型，翻译为 VHDL 或 Verilog 硬件描述，再交由第三方工具（如 AMD/Xilinx Vivado）综合。提供与 `torch.nn.Sequential` 用法一致的 Sequential 封装，可直接生成整个网络的硬件设计；开发基于 PyTorch，要求 Python 3.12+，经 pip 或 git 安装，模拟测试需 GHDL/Icarus Verilog。由杜伊斯堡-埃森大学嵌入式智能系统实验室维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持定点与纯整数（integer-only）量化的神经网络层
- Sequential 封装可训练后直接生成整个网络的 VHDL/Verilog 设计
- 输出交由第三方综合工具（如 Vivado）继续流程
- 提供插件系统与 MNIST 示例、IR（torch2ir/ir2vhdl）文档

## 适用场景

- 训练量化网络并生成可在 FPGA 上部署的硬件描述
- 为嵌入式系统做硬件-软件协同设计的神经网络建模
- 在 Vivado 等综合工具流程中复用 PyTorch 训练的模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Design, train and compile neural networks optimized specifically for FPGAs.
> L6: * Design and train it using the quantized layers of the `elasticai.creator.nn` package.
> L13: The project is part of the elasticAI ecosystem developed by the Intelligent Embedded Systems Lab of the University 

## 星数曲线

```mermaid
xychart-beta
    title "es-ude/elastic-ai.creator 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-20 27 → 2026-12-19 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2e36447334eb` · [字段定义](../../DATASET.md)*
