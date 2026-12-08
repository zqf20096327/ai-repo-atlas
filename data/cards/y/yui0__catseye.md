# yui0/catseye

⭐ 33 · C · 推送 2026-12-06 · [GitHub](https://github.com/yui0/catseye) · 个人维护 · 中文 README

**C 语言单头文件神经网络库，直接训练与推理**

以 catseye.h 单头文件形式提供的 C 语言神经网络库，无需安装、直接包含后用 C 编写模型。支持 MLP、卷积/反卷积、批归一化等层类型，多种激活函数与优化算法，读取 PNG/MNIST/CIFAR 数据，含数据增强与 OpenCL/OpenGL 的 GPGPU 路径。仓库另含 GGUF/LLM 推理运行时、语音转录 CLI、PLaMo 翻译 CLI、超分辨率与 word2vec 示例。构建用 make，Colab 提供示例演示。日文 README 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单头文件、无需安装，include 后即可编写模型
- 覆盖 CNN、自编码器、GAN、感知机等网络与 MNIST/CIFAR 数据加载
- OpenCL/OpenGL 支持 GPGPU 运算
- 附带 GGUF/LLM 推理运行时与语音转录、翻译 CLI

## 适用场景

- 在 C 项目里训练 CNN 识别手写数字或 CIFAR 图片
- 运行自编码器与 GAN 示例生成图像
- 用 Colab 笔记本在线跑 MNIST/CIFAR 训练示例

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Neural network library and applications in C.
> L25:  - Just include catseye.h and write your model in c. There is nothing to install.
> L33: - Supported networks:

## 星数曲线

```mermaid
xychart-beta
    title "yui0/catseye 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-08 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8a55dc4e01c2` · [字段定义](../../DATASET.md)*
